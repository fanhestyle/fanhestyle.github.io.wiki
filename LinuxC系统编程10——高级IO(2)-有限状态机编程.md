# 1. 简介

简单流程： 自然流程是结构化的  
复杂流程：  自然流程不是结构化的 

简单流程一般是我们人类可以模拟的，使用简单的顺序和少量的分支判断语句就可以模拟整个过程    
复杂流程则包含着比较多的跳转，无法顺序进行模拟   

举例：某些网银验证模块，比如系统监测到用户的异常举动（某次突然取走大笔金额，或者是突然在异地登陆等），系统会让用户输入密码，如果用户输入正确，那么还是假装用户输入出错（防止脚本攻击等），让用户再次输入，这样一个简单的模块，它的流程也难以用简单流程来描述    

tips：现实生活中的绝大部分的流程处理都是复杂流程   

# 2. 以下使用了一个有限状态机的程序，用来在不同的设备上拷贝数据(一个简单的中继）   

```
#define TTY1 "/dev/tty11"
#define TTY2 "/dev/tty12"
#define BUFSIZE 1024

enum { STATE_R = 1, STATE_W, STATE_Ex, STATE_T };

struct fsm_st {
  int state;
  int sfd;
  int dfd;
  int len;
  int pos;
  char buf[BUFSIZE];
  char *errstring;
};

static void fsm_drive(struct fsm_st *pfsm) {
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
    //do sth...
    break;

  default:
    abort();
    break;
  }
}

static void relay(int fd1, int fd2) {
  int fd1_save, fd2_save;

  struct fsm_st fsm12, fsm21;

  fd1_save = fcntl(fd1, F_GETFL);
  fcntl(fd1, F_SETFL, fd1_save | O_NONBLOCK);

  fd2_save = fcntl(fd2, F_SETFL);
  fcntl(fd2, F_SETFL, fd2_save | O_NONBLOCK);

  fsm12.state = STATE_R;
  fsm12.sfd = fd1;
  fsm12.dfd = fd2;
  fsm12.pos = 0;
  fsm12.len = 0;

  fsm21.state = STATE_R;
  fsm21.sfd = fd2;
  fsm21.dfd = fd1;
  fsm21.pos = 0;
  fsm21.len = 0;

  while (fsm12.state != STATE_T || fsm21.state != STATE_T) {
    fsm_drive(&fsm12);
    fsm_drive(&fsm21);
  }

  fcntl(fd1, F_SETFL, fd1_save);
  fcntl(fd2, F_SETFL, fd2_save);
}

int main() {
  int fd1, fd2;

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

  relay(fd1, fd2);

  close(fd2);
  close(fd1);
}

```

















 


