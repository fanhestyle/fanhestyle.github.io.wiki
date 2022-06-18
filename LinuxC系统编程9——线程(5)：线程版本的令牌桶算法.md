# 1. 简介

在进程阶段，我们使用了交叉分配等方式实现了多个任务如何分配处理，本文介绍2部分内容： （1）线程池的简单实现 （2）线程的令牌桶算法   

# 2. 线程的任务池 【生产者消费者模型】

```
#define LEFT 30000000
#define RIGHT 30000200
#define THRNUM 4

static int num = 0;
static pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

static void *thr_prime(void *ptr) {

  int i;
  int mark;

  while (1) {

    pthread_mutex_lock(&mutex);
    while (num == 0) {
      pthread_mutex_unlock(&mutex);
      sched_yield();
      pthread_mutex_lock(&mutex);
    }

    if (num == -1) {
      pthread_mutex_unlock(&mutex);
      break;
    }

    i = num;
    num = 0;
    pthread_mutex_unlock(&mutex);

    mark = 1;
    for (int j = 2; j < i / 2; j++) {
      if (i % j == 0) {
        mark = 0;
        break;
      }
    }
    if (mark)
      printf("[%d]%d is a primer\n", (int)ptr, i);
  }

  pthread_exit(NULL);
}

int main() {

  pthread_t tid[THRNUM];

  for (int i = 0; i < THRNUM; i++) {
    int err = pthread_create(tid + i, NULL, thr_prime, (void *)i);
    if (err) {
      fprintf(stderr, "pthread_create error");
      exit(1);
    }
  }

  for (int i = LEFT; i <= RIGHT; i++) {
    pthread_mutex_lock(&mutex);
    while (num != 0) {
      pthread_mutex_unlock(&mutex);
      sched_yield();
      pthread_mutex_lock(&mutex);
    }
    num = i;
    pthread_mutex_unlock(&mutex);
  }

  //这一行复制 num = -1，需要添加一大段
  //保证main线程不会在放入RIGHT这个值之后
  //立刻自己抢到锁，并且把RIGHT赋值为-1，导致
  //最后这个数没有处理
  pthread_mutex_lock(&mutex);
  while (num != 0) {
    pthread_mutex_unlock(&mutex);
    sched_yield();
    pthread_mutex_lock(&mutex);
  }
  num = -1;
  pthread_mutex_unlock(&mutex);

  for (int i = 0; i < THRNUM; i++) {
    pthread_join(tid[i], NULL);
  }

  pthread_mutex_destroy(&mutex);
  exit(0);
}

```
说明： 以上程序实现的是一个查询法方式的生产者消费者模型，更好的方式是使用通知法来处理  


# 3. 令牌桶库的多线程版本  








