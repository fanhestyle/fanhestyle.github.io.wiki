# 1. 简介 

之前我们有介绍过线程发生竞争的问题，如何解决竞争的问题呢？一种方案是使用互斥量    

# 2. 互斥量

在POSIX中互斥量是 pthread_mutex_t 类型的变量   

```
int  pthread_mutex_init(pthread_mutex_t  *mutex,  const  pthread_mutex‐
       attr_t *mutexattr);

int pthread_mutex_lock(pthread_mutex_t *mutex);

int pthread_mutex_trylock(pthread_mutex_t *mutex);

int pthread_mutex_unlock(pthread_mutex_t *mutex);

int pthread_mutex_destroy(pthread_mutex_t *mutex);
```
以上这些函数就是操作互斥量的。互斥量可以在临界区（引入冲突的代码段）之前lock住，在临界区之后unlock 。互斥量并不是限制某个变量，它是通过限制代码的运行互斥来实现保护资源的   
  

# 3. 互斥量示例  

## 3.1 示例1：通过互斥量保护文件读写  


```
#define THRNUM 20
#define FNAME "/tmp/out"
#define LINESIZE 1024

static pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

static void *thr_add(void *p) {
  FILE *fp = fopen(FNAME, "r+");
  if (!fp) {
    exit(1);
  }

  char linebuf[LINESIZE];

  pthread_mutex_lock(&mutex);
  fgets(linebuf, LINESIZE, fp);
  fseek(fp, 0, SEEK_SET);
  fprintf(fp, "%d\n", atoi(linebuf) + 1);
  fclose(fp);
  pthread_mutex_unlock(&mutex);

  pthread_exit(NULL);
}

int main() {

  pthread_t tid[THRNUM];

  for (int i = 0; i < THRNUM; i++) {
    int err = pthread_create(tid + i, NULL, thr_add, NULL);
    if (err) {
      fprintf(stderr, "error\n");
      exit(1);
    }
  }

  for (int i = 0; i < THRNUM; i++)
    pthread_join(tid[i], NULL);

  exit(0);
}

```

## 3.2 在控制台输出  

```
static void *func(void *p) {
  int c = 'a' + (int)p;

  while (1)
    write(1, &c, 1);

  pthread_exit(0);
}

const int THRNUM = 4;

int main() {

  pthread_t tid[THRNUM];

  for (int i = 0; i < THRNUM; i++) {
    int err = pthread_create(tid + i, NULL, func, (void *)i);
    if (err) {
      fprintf(stderr, "error\n");
      exit(1);
    }
  }

  alarm(5);

  for (int i = 0; i < THRNUM; i++)
    pthread_join(tid[i], NULL);

  exit(0);
}

```
以上代码在控制台混乱的输出5s钟的 a b c d 字母，字母顺序是乱序的     


## 3.3 修改以上程序，使得输出工整的 ”abcd“    

```
#define THRNUM 4
static pthread_mutex_t mut[THRNUM];

static int next(int i) {
  if (i + 1 >= THRNUM)
    return 0;
  return i + 1;
}

static void *func(void *p) {
  int i = (int)p;
  int c = 'a' + i;

  while (1) {
    pthread_mutex_lock(mut + i);
    write(1, &c, 1);
    pthread_mutex_unlock(mut + next(i));
  }

  pthread_exit(0);
}

int main() {

  pthread_t tid[THRNUM];

  for (int i = 0; i < THRNUM; i++) {
    pthread_mutex_init(mut + i, NULL);
    pthread_mutex_lock(mut + i);
    int err = pthread_create(tid + i, NULL, func, (void *)i);
    if (err) {
      fprintf(stderr, "error\n");
      exit(1);
    }
  }

  alarm(5);

  pthread_mutex_unlock(mut);

  for (int i = 0; i < THRNUM; i++)
    pthread_join(tid[i], NULL);

  exit(0);
}
```

通过4个mutex构成了一个锁链，a解锁b的锁，b解锁c的锁，c解锁d的锁，d解锁a的锁，由此可以打印 abcd    









