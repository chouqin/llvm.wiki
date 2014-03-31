这几天看了一下llvm的一些代码和文档，还有一些相关的博客，做个总结，放在这边。

## llvm官方文档

[官方文档](http://llvm.org/docs/)当然还是最重要的资源，其中几篇比较重要的：

* [Getting Started with the LLVM System](http://llvm.org/docs/GettingStarted.html)，是llvm的基本介绍，包括如何编译llvm，整个项目的代码结构等

* [The Architecture of LLVM](http://www.aosabook.org/en/llvm.html)，介绍了llvm的整体架构，对于研究llvm的内部实现能够提供一个指引作用

* [LLVM Programmer’s Manual](http://llvm.org/docs/ProgrammersManual.html#the-argument-class)，介绍了llvm提供的常用数据结构和几个比较重要的类

* [LLVM Coding Standards](http://llvm.org/docs/ProgrammersManual.html)，llvm的C++编码规范，可以大概了解一下。里面提到了使用C++11，但现在的版本(llvm-3.4)还没有用到C++11的特性

* [The LLVM Target-Independent Code Generator](http://llvm.org/docs/CodeGenerator.html)，从llvm IR到生成机器码的整个过程，经历了哪些基本步骤

## 推荐博客

* [Eli BenderSky's WebSite](http://eli.thegreenplace.net/category/programming/llvm-clang/)，这个分类里有一些关于llvm的文章写得很不错，特别是其中的[Life of an instruction in LLVM](http://eli.thegreenplace.net/2012/11/24/life-of-an-instruction-in-llvm/),可以对照上面的[The LLVM Target-Independent Code Generator](http://llvm.org/docs/CodeGenerator.html)一起看。

* [SHINING的博客](http://blog.csdn.net/snsn1984/article/category/1249418)，这个是中文博客，设计的内容不深，但是里面的两个模块,[LLVM每日谈](http://blog.csdn.net/column/details/llvm-study.html)，和[LLVM零基础学习](http://blog.csdn.net/column/details/llvm.html)作为入门介绍还是很不错的。

* [灵犀志趣](http://www.lingcc.com/)，这个也是一个中文博客，相对来说讲的内容更加深入一点，里面的一些八卦也蛮有意思的:-)。