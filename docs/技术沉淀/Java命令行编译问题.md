---
title: Java命令行编译问题
date: 2026-12-05
---

# Java命令行编译问题

## cmd编译运行的命令

1.编译：
```
javac Test.java
```
此时会编译出一个.class文件。

当源码中出现中文时，编译时需要指定编码为UTF-8。例如：
```
javac -encoding UTF-8 Test.java
```

2.运行：
```
java Test
```

## 常见问题

1.cmd命令行编译运行时最好要在src目录下执行，这样编译时才能找到源文件。定义多个包时找不到。例如：
```
cd D:\Java\src
```

2.当源码出现中文时，需要在编译时指定编码为UTF-8。例如：
```
javac -encoding UTF-8 Test.java
```



