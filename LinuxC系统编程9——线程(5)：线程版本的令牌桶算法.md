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

mytbf.h
```
//令牌桶的上限（允许申请多少个令牌桶）
#define MYTBF_MAX  1024
//可以通过void方式来隐藏内部实现
typedef void mytbf_t;

mytbf_t* mytbf_init(int, int);
int mytbf_fetchtoken(mytbf_t *, int);
int mytbf_returntoken(mytbf_t*, int);
int mytbf_destroy(mytbf_t *);
```

mytbf.c  
```
static pthread_mutex_t mut_job = PTHREAD_MUTEX_INITIALIZER;
static pthread_t tid_alrm;
static pthread_once_t init_once;

struct mytbf_st {
  int cps;   //每秒钟的流控（char per second)
  int burst; //最大令牌值
  int token; //令牌数
  int pos;   //令牌桶在数组中的位置
  pthread_mutex_t mutex;
};

static int inited = 0;

typedef void (*sighandler_t)(int);
static sighandler_t alarm_handler_save;

//令牌桶的数组
//库支持1024个不同类型的token，并把它们放在数组中统一管理
static struct mytbf_st *job[MYTBF_MAX];

static int get_free_pos_unlock(void) {
  for (int i = 0; i < MYTBF_MAX; i++) {
    if (job[i] == NULL)
      return i;
  }
  return -1;
}

static void *thr_alrm(void *p) {
  while (1) {
    pthread_mutex_lock(&mut_job);
    for (int i = 0; i < MYTBF_MAX; i++) {
      if (job[i] != NULL) {
        pthread_mutex_lock(&job[i]->mutex);
        job[i]->token += job[i]->cps;
        if (job[i]->token > job[i]->burst)
          job[i]->token = job[i]->burst;
        pthread_mutex_unlock(&job[i]->mutex);
      }
    }
    pthread_mutex_unlock(&mut_job);
    sleep(1);
  }
}
void module_unload() {

  pthread_cancel(tid_alrm);
  pthread_join(tid_alrm, NULL);

  for (int i = 0; i < MYTBF_MAX; i++) {
    if (job[i] != NULL) {
      mytbf_destroy(job[i]);
    }
  }
  pthread_mutex_destroy(&mut_job);
}

void module_load() {
  int err = pthread_create(&tid_alrm, NULL, thr_alrm, NULL);
  if (err) {
    fprintf(stderr, "create failed!\n");
    exit(1);
  }

  //模块卸载的地方，钩子函数，退出模块时调用
  atexit(module_unload);
}

mytbf_t *mytbf_init(int cps, int burst) {
  struct mytbf_st *self;

  /*
    if (!inited) {
      module_load();
      inited = 1;
    }
  */

  pthread_once(&init_once, module_load);

  self = malloc(sizeof(*self));
  if (self == NULL)
    return NULL;

  self->token = 0;
  self->cps = cps;
  self->burst = burst;
  pthread_mutex_init(&self->mutex, NULL);

  pthread_mutex_lock(&mut_job);
  int pos = get_free_pos_unlock();
  if (pos < 0) {
    pthread_mutex_unlock(&mut_job);
    free(self);
    return NULL;
  }

  self->pos = pos;
  job[pos] = self;

  pthread_mutex_unlock(&mut_job);

  return self;
}

int mytbf_fetchtoken(mytbf_t *ptr, int size) {
  struct mytbf_st *me = ptr;

  if (size <= 0)
    return -EINVAL;

  pthread_mutex_lock(&me->mutex);
  while (me->token <= 0) {
    pthread_mutex_unlock(&me->mutex);
    sched_yield();
    pthread_mutex_lock(&me->mutex);
  }

  int n = (me->token < size ? me->token : size);
  me->token -= n;
  pthread_mutex_unlock(&me->mutex);

  return n;
}

int mytbf_returntoken(mytbf_t *ptr, int size) {

  if (size <= 0)
    return -EINVAL;

  struct mytbf_st *me = ptr;

  pthread_mutex_lock(&me->mutex);
  me->token += size;
  if (me->token > me->burst)
    me->token = me->burst;
  pthread_mutex_unlock(&me->mutex);

  //即使用户换的个数超过最大值，有一些被丢弃
  //我们也告诉用户偿还成功
  return size;
}

int mytbf_destroy(mytbf_t *ptr) {
  struct mytbf_st *self = ptr;
  pthread_mutex_lock(&mut_job);
  job[self->pos] = NULL;
  pthread_mutex_unlock(&mut_job);
  free(ptr);
  pthread_mutex_destroy(&self->mutex);
  return 0;
}

```

以上代码还是有一些不太好的实现：使用的查询方法，存在忙等的情况，代码在 `mytbf_fetchtoken` 函数中的下面一段代码：

```
  while (me->token <= 0) {
    pthread_mutex_unlock(&me->mutex);
    sched_yield();
    pthread_mutex_lock(&me->mutex);
  }
```

一直在不停的放开和获取锁，导致CPU的使用率很高。 可以通过信号量的方式来实现通知的方式改进程序的效率      


# 4. 多线程编程一些技巧  

（1）在调试竞争的时候，可以通过添加一些sleep语句，放大冲突，便于我们找到问题   
（2）在临界区中的代码要严格防止跳转语句的调用（包括return，函数调用等）， 分析每一处跳转处的锁状态，不合理的要处理   















