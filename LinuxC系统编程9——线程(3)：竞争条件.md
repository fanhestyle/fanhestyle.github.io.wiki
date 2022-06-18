# 1. 简介

本文介绍线程在协同工作时，由于操作共享的资源，会导致出现竞争的情况  

# 2. 竞争的示例 

以下程序实现一个使用多线程计算质数的问题   

```
#define LEFT 30000000
#define RIGHT 30000200
#define THRNUM (RIGHT - LEFT + 1)

static void *thr_prime(void *ptr) {
  int i = *(int *)(ptr);
  int mark = 1;
  for (int j = 2; j < i / 2; j++) {
    if (i % j == 0) {
      mark = 0;
      break;
    }
  }
  if (mark)
    printf("%d is a primer\n", i);

  pthread_exit(NULL);
}

int main() {

  pthread_t tid[THRNUM];

  for (int i = LEFT; i <= RIGHT; i++) {
    int err = pthread_create(tid + (i - LEFT), NULL, thr_prime, &i);
    if (err) {
      fprintf(stderr, "pthread_create error");
      exit(1);
    }
  }

  for (int i = LEFT; i <= RIGHT; i++) {
    pthread_join(tid[i - LEFT], NULL);
  }
}

```
运行程序，发现出错的输出如下图：  

```
hzx@hzx-vm:~/workspace/linuxc/thread$ gcc prime.c -o prime -pthread
hzx@hzx-vm:~/workspace/linuxc/thread$ ./prime 
30000037 is a primer
hzx@hzx-vm:~/workspace/linuxc/thread$ ./prime 
30000037 is a primer
hzx@hzx-vm:~/workspace/linuxc/thread$ ./prime 
30000023 is a primer
hzx@hzx-vm:~/workspace/linuxc/thread$ ./prime 
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000023 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000023 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000023 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
30000163 is a primer
hzx@hzx-vm:~/workspace/linuxc/thread$ 
```
可以看到输出的结果非常的混乱，有时候是这样，有时候是那样。之所以出现这样的原因在于我们的线程在处理的过程中发生了竞争。具体竞争的点在于我们传入的参数  int err = pthread_create(tid + (i - LEFT), NULL, thr_prime, &i); 我们最后传入的参数是&i，导致所有进程都去操作同一段的空间i，但是这个i会在循环中一直变化，从而引发竞争。  

如果调试竞争的程序呢？ **我们可以这样去做，我们在线程中新增 sleep 函数，这样相当于把线程的执行时间拉长，让线程更有几率出现竞争**  

- 改进的版本1，我们在传递参数的时候，直接传入值类型的i就可以让程序正确运行  

```
#define LEFT 30000000
#define RIGHT 30000200
#define THRNUM (RIGHT - LEFT + 1)

static void *thr_prime(void *ptr) {
  int i = (int)ptr;
  int mark = 1;
  for (int j = 2; j < i / 2; j++) {
    if (i % j == 0) {
      mark = 0;
      break;
    }
  }
  if (mark)
    printf("%d is a primer\n", i);

  pthread_exit(NULL);
}

int main() {

  pthread_t tid[THRNUM];

  for (int i = LEFT; i <= RIGHT; i++) {
    int err = pthread_create(tid + (i - LEFT), NULL, thr_prime, (void*)i);
    if (err) {
      fprintf(stderr, "pthread_create error");
      exit(1);
    }
  }

  for (int i = LEFT; i <= RIGHT; i++) {
    pthread_join(tid[i - LEFT], NULL);
  }
}

```

- 改进版本2   

在改进版本1中，程序编译的时候会给出一些警告（毕竟我们强转类型到int了），我们可以使用结构体来更优雅的传递参数，也是线程中传递参数推荐的方式  

```
#define LEFT 30000000
#define RIGHT 30000200
#define THRNUM (RIGHT - LEFT + 1)

struct thr_arg_st {
  int n;
};

static void *thr_prime(void *ptr) {
  int i;
  struct thr_arg_st *p = (struct thr_arg_st *)ptr;
  i = p->n;
  //free(p);
  int mark = 1;
  for (int j = 2; j < i / 2; j++) {
    if (i % j == 0) {
      mark = 0;
      break;
    }
  }
  if (mark)
    printf("%d is a primer\n", i);
  pthread_exit(ptr);
}

int main() {

  pthread_t tid[THRNUM];
  struct thr_arg_st *p;

  for (int i = LEFT; i <= RIGHT; i++) {
    p = malloc(sizeof(*p));
    if (p == NULL) {
      perror("malloc()");
      exit(1);
    }
    p->n = i;

    int err = pthread_create(tid + (i - LEFT), NULL, thr_prime, p);
    if (err) {
      fprintf(stderr, "pthread_create error");
      exit(1);
    }
  }

  void *ptr;
  for (int i = LEFT; i <= RIGHT; i++) {
    pthread_join(tid[i - LEFT], &ptr);
    free(ptr);
  }
}

```
代码细节：  
1. 使用一个结构体封装了线程传递的值   
2. 线程申请的空间在结尾处使用thread_exit传出，在main线程中释放（pthread_join）   










