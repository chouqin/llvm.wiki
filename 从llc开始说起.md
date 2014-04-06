## 调用堆栈

```
llc.exe!main(int argc, char * * argv) 行 197	C++
llc.exe!compileModule(char * * argv, llvm::LLVMContext & Context) 行 377	C++
llc.exe!llvm::legacy::PassManager::run(llvm::Module & M) 行 1747	C++
llc.exe!llvm::legacy::PassManagerImpl::run(llvm::Module & M) 行 1711	C++
llc.exe!`anonymous namespace'::MPPassManager::runOnModule(llvm::Module & M) 行 1616	C++
llc.exe!llvm::FPPassManager::runOnModule(llvm::Module & M) 行 1558	C++
llc.exe!llvm::FPPassManager::runOnFunction(llvm::Function & F) 行 1538	C++
llc.exe!llvm::MachineFunctionPass::runOnFunction(llvm::Function & F) 行 34	C++
llc.exe!llvm::SelectionDAGISel::runOnMachineFunction(llvm::MachineFunction & mf) 行 437	C++
llc.exe!llvm::SelectionDAGISel::SelectAllBasicBlocks(const llvm::Function & Fn) 行 1192	C++
llc.exe!llvm::SelectionDAGISel::SelectBasicBlock(llvm::ilist_iterator<llvm::Instruction const > Begin, llvm::ilist_iterator<llvm::Instruction const > End, bool & HadTailCall) 行 585	C++
llc.exe!llvm::SelectionDAGISel::CodeGenAndEmitDAG() 行 667	C++
llc.exe!llvm::SelectionDAG::LegalizeTypes() 行 1107	C++
llc.exe!llvm::DAGTypeLegalizer::run() 行 238	C++
llc.exe!llvm::DAGTypeLegalizer::ExpandIntegerResult(llvm::SDNode * N, unsigned int ResNo) 行 1116	C++
llc.exe!llvm::DAGTypeLegalizer::ExpandIntRes_MUL(llvm::SDNode * N, llvm::SDValue & Lo, llvm::SDValue & Hi) 行 1922	C++
```

## PassManager

### llc 通过PM.add添加Pass

比如：
```
Target.addPassesToEmitFile(PM, FOS, FileType, NoVerify,
                                   StartAfterID, StopAfterID)（由LLVMTargetMachine实现）
PM.add(TLI);
```

### llc调用PM.run执行每一个Pass


### PassManager的run

大概执行过程：

```cpp
bool PassManagerImpl::run(Module &M) {
  bool Changed = false;
  TimingInfo::createTheTimeInfo();

  dumpArguments();
  dumpPasses();

  SmallVectorImpl<ImmutablePass *>& IPV = getImmutablePasses();
  for (SmallVectorImpl<ImmutablePass *>::const_iterator I = IPV.begin(),
       E = IPV.end(); I != E; ++I) {
    Changed |= (*I)->doInitialization(M);
  }

  initializeAllAnalysisInfo();
  for (unsigned Index = 0; Index < getNumContainedManagers(); ++Index)
    Changed |= getContainedManager(Index)->runOnModule(M);

  for (SmallVectorImpl<ImmutablePass *>::const_iterator I = IPV.begin(),
       E = IPV.end(); I != E; ++I) {
    Changed |= (*I)->doFinalization(M);
  }

  return Changed;
}
```

整体过程大概都是:

* ImmutablePass Initialization
* ContainedPass的run
* ImmutablePass Finalization

### FunctionPassManager是ModulePassManager里的一个Pass


## SelectionDAGISel

### 继承关系

![Inheritance diagram for llvm::SelectionDAGISel](http://llvm.org/doxygen/classllvm_1_1SelectionDAGISel__inherit__graph.png)

### 入口方法

`runOnMachineFunction`