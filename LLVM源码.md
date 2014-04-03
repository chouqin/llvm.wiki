## SelectionDAGISel.cpp

入口函数`runOnMachineFunction`,主要的执行过程，其实也就是CodeGen的各个阶段，
生成SelectionDAG，然后进行各种Legalize和Optimization，然后是IntructionSelection和Scheduling,
最后生成Machine Code.

其中前面的几个步骤（一直到Scheduling）都是由`SelectAllBasicBlocks`函数完成，
它遍历每一个Basic Block，通过`FastISel`（不一定所有的Target都有）来完成InstructionSelection的工作。
构建SelectionDAG和Legalize过程由`CodeGenAndEmitDAG`函数实现。对于`TerminatorInst`等指令的Selection需要通过`SelectBasicBlock`特殊处理。不能由`FastISel`处理的指令同样由`SelectBasicBlock`处理。
最后调用`FinishBasicBlock`完成。

几个问题：

* `CodeGenAndEmitDAG`好像被调用了很多次，在各个不同的阶段
* emit代码好像也生成了很多次

## TargetMachine

获取TargetRegisterInfo, DataLayout等

## TargetLowering

实现各种TargetLowering的操作，同时Target通过它提供的接口使类型或者Operation失效。
