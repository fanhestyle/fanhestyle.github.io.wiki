# 1. 简介

为了实现一个简单的生产者——消费者模型，本文实现一个线程间相互操作的管道实现    

```
#include <sys/types.h>

#define PIPESIZE 1024
#define MYPIPE_READ 1
#define MYPIPE_WRITE 2

typedef void mypipe_t;

mypipe_t *mypipe_init(void);

int mypipe_register(mypipe_t *, int opmap);
int mypipe_unregister(mypipe_t *, int opmap);

int mypipe_read(mypipe_t *, void *buf, size_t size);
int mypipe_write(mypipe_t *, void *buf, size_t size);

int mypipe_destroy(mypipe_t *);

```

```
#include "mypipe.h"

#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

struct mypipe_st {
  int head;
  int tail;
  char data[PIPESIZE];
  int datasize;
  int count_rd;
  int count_wr;
  pthread_mutex_t mut;
  pthread_cond_t cond;
};

int next(int pos) {
  if (pos < PIPESIZE)
    return pos + 1;
  else
    return 0;
}

static int mypipe_readbyte_unlock(struct mypipe_st *me, char *buf) {
  if (me->datasize <= 0)
    return -1;

  *buf = me->data[me->head];
  me->head = next(me->head);
  me->datasize--;
  return 0;
}

int mypipe_register(mypipe_t *ptr, int opmap) {
  struct mypipe_st *me = ptr;

  pthread_mutex_lock(&me->mut);
  if (opmap & MYPIPE_READ) {
    me->count_rd++;
  }
  if (opmap & MYPIPE_WRITE) {
    me->count_wr++;
  }

  pthread_cond_broadcast(&me->cond);
  while (me->count_rd <= 0 || me->count_wr <= 0) {
    pthread_cond_wait(&me->cond, &me->mut);
  }
  pthread_mutex_unlock(&me->mut);

  return 0;
}

int mypipe_unregister(mypipe_t *ptr, int opmap) {
  struct mypipe_st *me = ptr;

  pthread_mutex_lock(&me->mut);

  if (opmap & MYPIPE_READ)
    me->count_rd--;
  if (opmap & MYPIPE_WRITE)
    me->count_wr--;

  pthread_cond_broadcast(&me->cond);
  pthread_mutex_unlock(&me->mut);

  return 0;
}

mypipe_t *mypipe_init(void) {
  struct mypipe_st *me;

  me = malloc(sizeof(*me));
  if (me == NULL)
    return NULL;

  me->head = 0;
  me->tail = 0;
  me->datasize = 0;
  me->count_rd = 0;
  me->count_wr = 0;
  pthread_mutex_init(&me->mut, NULL);
  pthread_cond_init(&me->cond, NULL);

  return me;
}

int mypipe_read(mypipe_t *ptr, void *buf, size_t size) {
  struct mypipe_st *me = ptr;
  pthread_mutex_lock(&me->mut);

  while (me->datasize <= 0 && me->count_wr > 0)
    pthread_cond_wait(&me->cond, &me->mut);

  if (me->datasize <= 0 && me->count_wr <= 0) {
    pthread_mutex_unlock(&me->mut);
    return 0;
  }

  int i;
  for (i = 0; i < size; i++) {
    if (mypipe_readbyte_unlock(me, buf + i) != 0)
      break;
  }

  pthread_cond_broadcast(&me->cond);
  pthread_mutex_unlock(&me->mut);

  return i;
}

int mypipe_write(mypipe_t *ptr, void *buf, size_t size) {
    struct mypipe_st *me = ptr;
    //TODO:
    return 0;
}

int mypipe_destroy(mypipe_t *ptr) {
  struct mypipe_st *me = ptr;
  pthread_mutex_destroy(&me->mut);
  pthread_cond_destroy(&me->cond);
  free(ptr);
  return 0;
}

```




