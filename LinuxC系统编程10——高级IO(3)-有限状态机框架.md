# 1. 简介

在之前有限状态机的基础上，本文提取其核心内容，构建一个简单的中继有限状态机的模板   

```
#include <sys/types.h>

enum { STATE_RUNNING = 1, STATE_CANCELED, STATE_OVER };

#define REL_JOBMAX 10000

struct rel_stat_st {
  int state;
  int fd1;
  int fd2;
  int64_t count12, count21;
};

/*
    返回值：
    > 0 : 成功，返回ID
    == -EINVAL 失败，参数非法
    == -ENOSPC 失败：任务数组满
    == -ENOMEM 失败：内存不足
*/

int rel_addjob(int fd1, int fd2);

/*
返回值：
 == 0：成功，指定任务被取消
 == -EINVAL 失败，参数非法
 == -EBUSY 失败，任务重复被取消

*/
int rel_canceljob(int id);

/*
返回值： ==0成功， ==-EINVAL：失败，参数非法
*/

int rel_waitjob(int id, struct rel_stat_st *);

/*
返回值 == 0，成功， ==-EINVAL：失败，参数非法
*/

int rel_statjob(int id, struct rel_stat_st *);

```

```
#include "relayer.h"
#include <errno.h>
#include <fcntl.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <unistd.h>

#define BUFSIZE 1024

enum { STATE_R = 1, STATE_W, STATE_Ex, STATE_T };

struct rel_fsm_st {
  int state;
  int sfd;
  int dfd;
  int len;
  int pos;
  char buf[BUFSIZE];
  char *errstring;
  int64_t count;
};

struct rel_job_st {
  int job_state;
  int fd1;
  int fd2;

  struct rel_fsm_st fsm12, fsm21;
  int fd1_save, fd2_save;
};

static struct rel_job_st *rel_job[REL_JOBMAX];
static pthread_mutex_t mut_rel_job = PTHREAD_MUTEX_INITIALIZER;
static pthread_once_t init_once = PTHREAD_ONCE_INIT;

static int get_free_pos_unlock() {
  for (int i = 0; i < REL_JOBMAX; i++)
    if (rel_job[i] != NULL)
      return i;
  return -1;
}

static void fsm_drive(struct rel_fsm_st *pfsm) {
  switch (pfsm->state) {
  case STATE_R: {
    pfsm->len = read(pfsm->sfd, pfsm->buf, BUFSIZE);
    if (pfsm->len == 0) {
      pfsm->state = STATE_T;
    } else if (pfsm->len < 0) {
      if (errno == EWOULDBLOCK)
        pfsm->state = STATE_R;
      else {
        pfsm->state = STATE_Ex;
        pfsm->errstring = "Read()";
      }
    } else {
      pfsm->pos = 0;
      pfsm->state = STATE_W;
    }
  } break;

  case STATE_W: {
    int ret = write(pfsm->dfd, pfsm->buf + pfsm->pos, pfsm->len);
    if (ret < 0) {
      if (errno == EWOULDBLOCK)
        pfsm->state = STATE_W;
      else {
        pfsm->state = STATE_Ex;
        pfsm->errstring = "Write()";
      }
    } else {
      pfsm->pos += ret;
      pfsm->len -= ret;
      if (pfsm->len == 0)
        pfsm->state = STATE_R;
      else
        pfsm->state = STATE_W;
    }

  } break;

  case STATE_Ex:
    perror(pfsm->errstring);
    pfsm->state = STATE_T;
    break;

  case STATE_T:
    // do sth...
    break;

  default:
    abort();
    break;
  }
}

static void *thr_relayer(void *ptr) {
  while (1) {
    pthread_mutex_lock(&mut_rel_job);
    for (int i = 0; i < REL_JOBMAX; i++) {
      if (rel_job[i] != NULL) {
        if (rel_job[i]->job_state == STATE_RUNNING) {
          fsm_drive(&rel_job[i]->fsm12);
          fsm_drive(&rel_job[i]->fsm21);

          if (rel_job[i]->fsm12.state == STATE_T &&
              rel_job[i]->fsm21.state == STATE_T) {
            rel_job[i]->job_state = STATE_OVER;
          }
        }
      }
    }
    pthread_mutex_unlock(&mut_rel_job);
  }
}

static void module_load(void) {
  pthread_t tid_relayer;
  int err = pthread_create(&tid_relayer, NULL, thr_relayer, NULL);
  if (err) {
    fprintf(stderr, "pthread_create()\n");
    exit(1);
  }
}

int rel_addjob(int fd1, int fd2) {
  struct rel_job_st *me;

  pthread_once(&init_once, module_load);

  me = malloc(sizeof(*me));
  if (me == NULL) {
    return -ENOMEM;
  }
  me->fd1 = fd1;
  me->fd2 = fd2;
  me->job_state = STATE_RUNNING;

  me->fd1_save = fcntl(me->fd1, F_GETFL);
  fcntl(me->fd1, F_SETFL, me->fd1_save | O_NONBLOCK);
  me->fd2_save = fcntl(me->fd2, F_GETFL);
  fcntl(me->fd2, F_SETFL, me->fd2_save | O_NONBLOCK);

  me->fsm12.sfd = me->fd1;
  me->fsm12.dfd = me->fd2;
  me->fsm12.state = STATE_R;

  me->fsm21.sfd = me->fd2;
  me->fsm21.dfd = me->fd1;
  me->fsm21.state = STATE_R;

  pthread_mutex_lock(&mut_rel_job);
  int pos = get_free_pos_unlock();
  if (pos < 0) {
    pthread_mutex_unlock(&mut_rel_job);
    fcntl(me->fd1, F_SETFL, me->fd1_save);
    fcntl(me->fd2, F_SETFL, me->fd2_save);
    free(me);
    return -ENOSPC;
  }

  rel_job[pos] = me;

  pthread_mutex_unlock(&mut_rel_job);

  return pos;
}

int rel_canceljob(int id);

int rel_waitjob(int id, struct rel_stat_st *);

int rel_statjob(int id, struct rel_stat_st *);

```

主程序：   

```
#define TTY1 "/dev/tty11"
#define TTY2 "/dev/tty12"

#define TTY3 "/dev/tty9"
#define TTY4 "/dev/tty10"

#define BUFSIZE 1024

int main() {
  int fd1, fd2, fd3, fd4;

  fd1 = open(TTY1, O_RDWR | O_NONBLOCK);
  if (fd1 < 0) {
    perror("open()");
    exit(1);
  }
  write(fd1, "TTY1\n", 5);

  fd2 = open(TTY2, O_RDWR | O_NONBLOCK);
  if (fd2 < 0) {
    perror("open()");
    exit(1);
  }
  write(fd2, "TTY2\n", 5);

  int job1 = rel_addjob(fd1, fd2);
  if (job1 < 0) {
    fprintf(stderr, "error\n");
    exit(1);
  }

  fd3 = open(TTY1, O_RDWR | O_NONBLOCK);
  if (fd3 < 0) {
    perror("open()");
    exit(1);
  }
  write(fd3, "TTY3\n", 5);

  fd4 = open(TTY2, O_RDWR | O_NONBLOCK);
  if (fd4 < 0) {
    perror("open()");
    exit(1);
  }
  write(fd4, "TTY4\n", 5);

  int job2 = rel_addjob(fd1, fd2);
  if (job2 < 0) {
    fprintf(stderr, "error\n");
    exit(1);
  }

  while (1)
    pause();

  close(fd4);
  close(fd3);
  close(fd2);
  close(fd1);
}

```






