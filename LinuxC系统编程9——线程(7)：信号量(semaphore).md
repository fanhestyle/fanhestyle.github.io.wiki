# 1. 简介 

信号量一般我们在操作系统中讲解的时候提到的最多，一般是作为PV操作进行讲解的，信号量可以完全由互斥锁(Mutex)+条件变量(Condition)来实现，本文介绍如何进行这样的实现。另外pthread也提供了semaphore的相关API供我们使用   

tips: semaphore的API不在 #include <pthread.h> 之中，而是独立的放在 <semaphore.h> 之中   

semaphore在pthread中的API如下   

```
#include <semaphore.h>

int sem_init(sem_t *sem, int pshared, unsigned int value); //参数pshared=0，表示线程之间共享
int sem_destroy(sem_t *sem);
int sem_post(sem_t *sem);    //V操作（释放资源）
int sem_wait(sem_t *sem);    //P操作（申请资源）
int sem_trywait(sem_t *sem);
int sem_timedwait(sem_t *sem, const struct timespec *abs_timeout);
int sem_getvalue(sem_t *sem, int *sval); //获取资源数量
```
以上的匿名的semaphore，还有一种命名的semaphore，使用类似于文件操作的API进行，包含的API包括：  

```
sem_t *sem_open(const char *name, int oflag);
sem_t *sem_open(const char *name, int oflag,
                       mode_t mode, unsigned int value);
int sem_close(sem_t *sem);
```



# 2. 


# 3. 信号量、互斥量、条件量区别

（1）互斥量由于解铃还须系铃人（A线程家加的锁只能由A线程自身解开），它只能保护临界区，有一种所有权的感觉   

（2）条件量：本质上还是锁，它的用途，还是围绕“共享资源”的。最典型的用途就是：防止不停地循环去判断一个共享资源是否满足某个条件。  
  
（3）信号量：信号量可以提供一种同步共享机制，相比较互斥量的独占式效果，信号量提供了一种相对灵活的占用方式，有点类似于int值，互斥量有点类似于bool值    


















# 4. 参考资料

1. [semaphore和mutex的区别？](https://www.zhihu.com/question/47704079)    
2. [信号量和条件变量的关系是什么？](https://www.zhihu.com/question/481951579)   
3. [pthread_cond_wait 为什么需要传递 mutex 参数？](https://www.zhihu.com/question/24116967)   






