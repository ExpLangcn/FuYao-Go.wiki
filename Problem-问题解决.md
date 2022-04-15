### panic报错
```
panic: runtime error: invalid memory address or nil pointer dereference
[signal 0xc0000005 code=0x0 addr=0x50 pc=0xc001bf]
```
<img width="1022" alt="image" src="https://user-images.githubusercontent.com/52586866/163550479-3fa92ff1-cdea-429e-a8a1-0d8b35db3724.png">

**清理内存，个人怀疑是内存的问题，nuclei官方回复：已经解决，但是我还是在内存较小的时候遇到了，所以怀疑是内存问题。**