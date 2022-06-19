# 1. 简介 

信号量一般我们在操作系统中讲解的时候提到的最多，一般是作为PV操作进行讲解的，信号量可以完全由互斥锁(Mutex)+条件变量(Condition)来实现，本文介绍如何进行这样的实现。另外pthread也提供了semaphore的相关API供我们使用   

tips: semaphore的API不在 #include <pthread.h> 之中，而是独立的放在 <semaphore.h> 之中   

# 2. 