# 1. 简介  

在之前介绍了互斥量的内容，本文接着介绍条件变量，它是用来进行线程同步的另外一种方式，条件变量的操作API有如下几个：  

```
#include <pthread.h>
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
int    pthread_cond_init(pthread_cond_t    *cond,    pthread_condattr_t
       *cond_attr);
int pthread_cond_signal(pthread_cond_t *cond);
int pthread_cond_broadcast(pthread_cond_t *cond);
int pthread_cond_wait(pthread_cond_t *cond, pthread_mutex_t *mutex);
int pthread_cond_timedwait(pthread_cond_t *cond,  pthread_mutex_t  *mu‐
       tex, const struct timespec *abstime);
int pthread_cond_destroy(pthread_cond_t *cond);
```   




