# 1. 简介 

我们可以把文件映射到进程的虚拟地址空间，使用的函数是 mmap   (memory-map)   
 
```
void *mmap(void *addr, size_t length, int prot, int flags,
                  int fd, off_t offset);
       int munmap(void *addr, size_t length);
```

