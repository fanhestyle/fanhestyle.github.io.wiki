# 1. 简介 

线程模型和进程有一些相似之处，它也是提供了创建和消亡等操作    

线程使用一个线程ID来标识，线程ID的类型是 pthread_t，这个类型在Linux上定义为long类型（但是在POSIX上该类型对用户来说是透明的，不能确定该类型就一定是整型的），判断进程ID是否相同使用 pthread_equal  

```
//相等返回非0，不等返回0
int pthread_equal(pthread_t t1, pthread_t t2); 
```

另外获取线程ID的函数（类似于进程中 getpid的功能）   

```
pthread_t pthread_self(void);
```

# 2. 创建线程   

```
#include <pthread.h>

int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                          void *(*start_routine) (void *), void *arg);
```

创建示例：  

```
static void *func(void *ptr) {
  puts("Thread is working!");
  return NULL;
}

int main() {
  pthread_t tid;

  puts("Begin!");

  int err = pthread_create(&tid, NULL, func, NULL);
  if (err) {
    fprintf(stderr, "pthread create %s\n", strerror(err));
  }

  puts("End!");
  sleep(1);

  exit(0);
}
```

tips: 线程在创建之后，它的调度运行先后顺序取决于调度器的调度策略，先后顺序是唔确定的    

# 3. 线程终止的方式   

（1）线程从启动例程返回，返回值是线程的退出码   
（2）线程调用 pthread_exit() 函数【类似于进程中的exit函数】 
（3）线程可以被同一进程中的其他线程取消(cancel)   

需要注意：**如果线程设置了一些钩子函数（使用pthread_cleanup_push）那么从最后一行return回去会导致钩子函数不被调用，需要显式的使用pthread_exit的调用**   

# 4. 线程资源的回收  

类似于进程，线程也有一个等待回收资源的函数  pthread_join (类似于进程中的wait函数）  

```
int pthread_join(pthread_t thread, void **retval);
```

# 5. 线程的钩子函数   

```
#include <pthread.h>

void pthread_cleanup_push(void (*routine)(void *),
                                 void *arg);
void pthread_cleanup_pop(int execute);
```
钩子函数有一个特殊的点需要注意：    
（1）钩子函数实际上是宏定义实现的，因此push和pop必须匹配，否则编译代码会报错    
（2）pop传入的参数标识是否执行之前push的钩子，这样比进程的atexit多了一点控制（可以决定是否执行）   
（3）pop的execute传入1标识执行，0标识弹出push的回调函数，但是不执行    

```
static void cleanup_action(void *p) { puts(p); }

static void *func(void *ptr) {
  puts("Thread is working!");

  pthread_cleanup_push(cleanup_action, "cleanup 1");
  pthread_cleanup_push(cleanup_action, "cleanup 2");
  pthread_cleanup_push(cleanup_action, "cleanup 3");

  puts("push over");

  pthread_cleanup_pop(1);
  pthread_cleanup_pop(1);
  pthread_cleanup_pop(0);

  return NULL;
}

int main() {

  puts("Begin!");

  pthread_t tid;

  int err = pthread_create(&tid, NULL, func, NULL);
  if (err) {
    fprintf(stderr, "pthread create %s\n", strerror(err));
  }

  pthread_join(tid, NULL);

  puts("End!");

  exit(0);
}
```

# 6. 进程取消   

可以给某个线程发送取消请求，使用 `pthread_cancel` 函数  

取消有2种状态：（1）允许（2）不允许  
设置是否允许取消的API：   
```
pthread_setcancelstate()

```

如果设置不允许取消，那么其他线程发送的pthread_cancel对设置了不允许取消的线程无任何作用   
允许取消：（1）异步cancel （2）推迟cancel【默认】->推迟至cancel点再响应   

```
pthread_setcanceltype：设置取消方式 
```


cancel点：POSIX定义的cancel点，都是可能引发阻塞的系统调用  

```
pthread_testcancel()：本函数啥都不做，就是设置一个取消点，可以强行在某处插入一个取消点    
```

举例如下：  

```
fd1 = open(...);
if(fd1 < 0){
  perror("open");
  exit(1);
}

fd2 = open(...);
if(fd2 < 0){
  perror("open");
  exit(1);
}

close(fd1);
close(fd2);

```

如果我们运行到fd2=open之前发生了其他线程发给我们的cancel要求，那么我们可能会退出，导致close(fd1)无法被调用，这种情况我们需要修改程序  

```
fd1 = open(...);
if(fd1 < 0){
  perror("open");
  exit(1);
}
pthread_cleanup_push(...,); //把close(fd1)放在这个钩子函数中

fd2 = open(...);
if(fd2 < 0){
  perror("open");
  exit(1);
}
pthread_cleanup_push(...,); //把close(fd2)放在这个钩子函数中
```
设置钩子函数就可以解决这个问题。那么是否有这样一种情况，当我们运行到 if(fd1<0)这行的时候程序就接收到cancel请求了呢？答案是可以的，但是我们的线程不会在这一行退出，由于pthread_cleanup_push也不是阻塞的系统调用，因此也会正常执行，它会在fd2 = open(...)，这一行响应cancel请求而退出【因为这一行是一个阻塞的系统调用】   


# 7. 线程分离  

```
int pthread_detach(pthread_t thread);
```
不在需要收取线程的资源，放飞线程了。当执行不相关的任务时，我们可以这样做    








  















