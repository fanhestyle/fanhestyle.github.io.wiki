# 1. 简介 

可以通过 `ipcs` (ipc show) 查询到三种IPC的进程，显示的结构包括三种类型的IPC机制：

- Message Queue  

- Semaphore Arrays   

- Shared Memory   

这三个机制都需要用一个 key 值来让通信双方都知道自己拿到了正确的通信渠道   
key值需要使用下面的API创建  

```
#include <sys/types.h>
#include <sys/ipc.h>
key_t ftok(const char *pathname, int proj_id);
```


# 2. API的特性  

以上的三种机制都是使用 ...get   ...op  ...ctl 的命名方式来设置的 

- MQ  

```
msgget();
msgop();
msgctl();
```

- Sem  

```

```

- Shm   

```

```














