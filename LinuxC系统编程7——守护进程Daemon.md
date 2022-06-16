# 1. 简介 

本文主要介绍守护进程相关的内容，涉及到session、process group等内容，关于这些结构相互关系的一个实现如下图所示（来自BSD）  

<img width="759" alt="截屏2022-06-16 07 31 43" src="https://user-images.githubusercontent.com/7200719/173959099-1caea4de-1768-4928-95db-04cf8d2c321b.png">


# 2. 编写守护进程的准则   

守护进程编写有一定的要求和步骤，按照如下过程编写即可准确编写一个正确的守护进程：  

1. 为了安全性可以适当设置umask，这样守护进程产生的新文件（可能是自己产生的也可能是守护进程调用其他三方库，三方库中产生的但是守护进程可能不完全知道，通过设置umask可以保证产生的文件权限受控）  
2. fork之后结束父进程，可以达到2个目的：（1）保证启动之后控制台立刻可以进行交互 （2）保证新的子进程不是一个组的leader，这样才可以调用setsid函数，产生新的session   
3. 调用setsid产生新session，调用之后新的session的控制终端被置为空   
4. 修改工作目录到根目录(/)， 防止守护进程占着某些文件导致文件系统无法卸载这些目录    
5. 0,1,2这些标准输入输出需要重定向到 /dev/null       
6. 其他没有必要使用的文件描述符需要被关闭   

以下是一个简单的守护进程的函数，通过调用它可以实现一个守护进程：   

```
void daemonize(const char *cmd)
{
    int i, fd0, fd1, fd2;
    pid_t pid;
    struct rlimit rl;
    struct sigaction sa;

    umask(0);

    if(getrlimit(RLIMIT_NOFILE, &rl) < 0){
        exit(0);
    }

    if((pid = fork()) < 0)
    {
        perror("fork()");
        exit(1);
    }

    if(pid > 0)
        exit(0);

    setsid();

    sa.sa_handler = SIG_IGN;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if(sigaction(SIGHUP, &sa, NULL) < 0){
        exit(0);
    }

//Double Fork方式，让新的session leader不在是守护进程
//确保了守护进程永远不会和control terminal挂上关系
    if((pid = fork()) < 0)
        exit(0);
    
    if(pid > 0)
        exit(0);

    if(chdir("/") < 0)
        exit(0);
    
    if(rl.rlim_max == RLIM_INFINITY)
        rl.rlim_max = 1024;
    for(int i = 0; i < rl.rlim_max; i++)
        close(i);

    fd0 = open("/dev/null", O_RDWR);
    fd1 = dup(0);
    fd2 = dup(0);

    openlog(cmd, LOG_CONS, LOG_DAEMON);
    if(fd0 != 0 || fd1 != 1 || fd2 != 2){
        syslog(LOG_ERR, "unexpected file descriptors %d %d", fd0, fd1, fd2);
        exit(1);
    }
}

```

# 3. 守护进程的单例模式   

有些时候我们不希望守护进程出现多个进程实例，如何做到这一点呢？  我们可以使用Linux提供的File和LockFile的机制做到这一点，我们让守护进程打开一个文件（这个文件一般可以设置在 /var/run 目录下（很多系统服务的程序也是这么干的），然后打开文件之后，立刻Lock住整个文件的内容，然后往文件中写入一些内容（一般写入进程的pid号） 这样后续如果创建第二个实例的时候，也会执行同样的代码，在写的时候会报错，我们基于这个错误关闭掉第二个尝试启动的相同守护进程，从而做到了单实例），代码如下：  

```
//此处的名字最好用我们自己的daemon名称命名，
//比如我的daemon名叫 aaad，那么此处的Lock文件
//名字应该是 /var/run/aaa.pid

#include <errno.h>

#define LOCKFILE "/var/run/daemon.pid"
#define LOCKMODE (S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH)

int lockfile(int fd) {
  struct flock fl;

  fl.l_type = F_WRLCK;
  fl.l_start = 0;
  fl.l_whence = SEEK_SET;
  fl.l_len = 0;
  return (fcntl(fd, F_SETLK, &fl));
}

int already_running(void) {
  int fd;
  char buf[16];

  fd = open(LOCKFILE, O_RDWR | O_CREAT, LOCKMODE);
  if (fd < 0) {
    syslog(LOG_ERR, "can't open %s: %s", LOCKFILE, strerror(errno));
    exit(1);
  }
  //这里多实例会lock失败
  if (lockfile(fd) < 0) {
    if (errno == EACCES || errno == EAGAIN) {
      close(fd);
      return (1);
    }
    syslog(LOG_ERR, "can't lock %s: %s", LOCKFILE, strerror(errno));
    exit(1);
  }
  ftruncate(fd, 0);
  sprintf(buf, "%ld", (long)getpid());
  write(fd, buf, strlen(buf) + 1);
  return (0);
}

```

# 4. 守护进程的配置重载入 

守护进程一般来说是在后台默默运行的，并且守护进程提供了配置文件供用户去修改以达到想要的功能，如何把用户的修改进行重新载入呢？（也就是不需要重启守护进程而做到重新载入修改的配置），做法是：我们设置守护进程的某些信号，接收到这些信号之后启动重新的处理, 做法有2种：（1）开辟一个新的线程做这件事  （2）直接使用signal handler做这件事    

## 4.1 使用线程的处理  

```
sigset_t	mask;

extern int already_running(void);

void
reread(void)
{
	/* ... */
}

void *
thr_fn(void *arg)
{
	int err, signo;

	for (;;) {
		err = sigwait(&mask, &signo);
		if (err != 0) {
			syslog(LOG_ERR, "sigwait failed");
			exit(1);
		}

		switch (signo) {
		case SIGHUP:
			syslog(LOG_INFO, "Re-reading configuration file");
			reread();
			break;

		case SIGTERM:
			syslog(LOG_INFO, "got SIGTERM; exiting");
			exit(0);

		default:
			syslog(LOG_INFO, "unexpected signal %d\n", signo);
		}
	}
	return(0);
}

int
main(int argc, char *argv[])
{
	int					err;
	pthread_t			tid;
	char				*cmd;
	struct sigaction	sa;

	if ((cmd = strrchr(argv[0], '/')) == NULL)
		cmd = argv[0];
	else
		cmd++;

	/*
	 * Become a daemon.
	 */
	daemonize(cmd);

	/*
	 * Make sure only one copy of the daemon is running.
	 */
	if (already_running()) {
		syslog(LOG_ERR, "daemon already running");
		exit(1);
	}

	/*
	 * Restore SIGHUP default and block all signals.
	 */
	sa.sa_handler = SIG_DFL;
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = 0;
	if (sigaction(SIGHUP, &sa, NULL) < 0)
		err_quit("%s: can't restore SIGHUP default");
	sigfillset(&mask);
	if ((err = pthread_sigmask(SIG_BLOCK, &mask, NULL)) != 0)
		err_exit(err, "SIG_BLOCK error");

	/*
	 * Create a thread to handle SIGHUP and SIGTERM.
	 */
	err = pthread_create(&tid, NULL, thr_fn, 0);
	if (err != 0)
		err_exit(err, "can't create thread");

	/*
	 * Proceed with the rest of the daemon.
	 */
	/* ... */
	exit(0);
}

```

## 4.2 使用信号的处理方式   


```
extern int lockfile(int);
extern int already_running(void);

void
reread(void)
{
	/* ... */
}

void
sigterm(int signo)
{
	syslog(LOG_INFO, "got SIGTERM; exiting");
	exit(0);
}

void
sighup(int signo)
{
	syslog(LOG_INFO, "Re-reading configuration file");
	reread();
}

int
main(int argc, char *argv[])
{
	char				*cmd;
	struct sigaction	sa;

	if ((cmd = strrchr(argv[0], '/')) == NULL)
		cmd = argv[0];
	else
		cmd++;

	/*
	 * Become a daemon.
	 */
	daemonize(cmd);

	/*
	 * Make sure only one copy of the daemon is running.
	 */
	if (already_running()) {
		syslog(LOG_ERR, "daemon already running");
		exit(1);
	}

	/*
	 * Handle signals of interest.
	 */
	sa.sa_handler = sigterm;
	sigemptyset(&sa.sa_mask);
	sigaddset(&sa.sa_mask, SIGHUP);
	sa.sa_flags = 0;
	if (sigaction(SIGTERM, &sa, NULL) < 0) {
		syslog(LOG_ERR, "can't catch SIGTERM: %s", strerror(errno));
		exit(1);
	}
	sa.sa_handler = sighup;
	sigemptyset(&sa.sa_mask);
	sigaddset(&sa.sa_mask, SIGTERM);
	sa.sa_flags = 0;
	if (sigaction(SIGHUP, &sa, NULL) < 0) {
		syslog(LOG_ERR, "can't catch SIGHUP: %s", strerror(errno));
		exit(1);
	}

	/*
	 * Proceed with the rest of the daemon.
	 */
	/* ... */
	exit(0);
}

```












