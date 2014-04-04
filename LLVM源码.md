## SelectionDAGISel.cpp

入口函数`runOnMachineFunction`,主要的执行过程，其实也就是CodeGen的各个阶段，
生成SelectionDAG，然后进行各种Legalize和Optimization，然后是IntructionSelection和Scheduling,
最后生成Machine Code.

其中前面的几个步骤（一直到Scheduling）都是由`SelectAllBasicBlocks`函数完成，
它遍历每一个Basic Block，通过`FastISel`（不一定所有的Target都有）来完成InstructionSelection的工作。
构建SelectionDAG和Legalize过程由`CodeGenAndEmitDAG`函数实现。对于`TerminatorInst`等指令的Selection需要通过`SelectBasicBlock`特殊处理。不能由`FastISel`处理的指令同样由`SelectBasicBlock`处理。
最后调用`FinishBasicBlock`完成。

比较重要的是Select函数，它由具体的target重载。在`SelectionDAGISel::DoInstructionSelection()`中被调用。

几个问题：

* `CodeGenAndEmitDAG`好像被调用了很多次，在各个不同的阶段
* emit代码好像也生成了很多次

## TargetMachine

获取TargetRegisterInfo, DataLayout等，比较重要的功能：

* get**Info, getDataLayout获取特定Target的类
*

## Target

* Function Pointer for create target description class
* Register function template

## DataLayout

接受一个字符串来定义Target的datatype size/offset/alignment信息。

只有具体的Target才有DataLayout属性，如X86TargetMachine就没有DataLayout,而X86_64TargetMachine有。

## TargetLowering

## TargetLowering

实现各种TargetLowering的操作，同时Target通过它提供的接口使类型或者Operation失效。

* addRegisterClass：定义legalized的类型
* setOperationAction: 定义legelized的Operation
* 很多Target相关的特性，比如Int divide是不是cheap等。

### 四种Action: Promote, Expand, Custom, Legal

对于Operation，如果Custom的话就会调用特定Target定义的LowerOperation函数。

## TargetFrameLowering

和DataLayout功能上类似，不过它可以被重载。

## SelectionDAG

* 提供很多返回特定类型的SDNode的函数

几个特定的函数对应了特定的几个类：

* `SelectionDAG::legalize()` => `SelectionDAGLegalize`
* `SelectionDAG::LegalizeTypes()` => `DAGTypeLegalizer`
* `SelectionDAG::combine()` => `DAGCombiner`，对应于各种优化。

调用关系：

SelectionDAG::legalize() --> TargetLowering::LowerOperation

## SelectionDAGBuilder

一个`FunctionLoweringInfo`成员，记录原始函数的信息。
 
