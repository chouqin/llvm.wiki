##两个接口类： 

PMDataManager, PMTopLevelManager

##层次：

因为有两个TopLevelManager，所以有两种路径，分别从PassManager和FunctionPassManager开始。

###从PassManager开始：

1. PassManager, PassManagerImpl: 管理Passes，其中PassManagerImpl是一种PMTopLevelManager，可以对外提供接口

2. MPPassManager，是Pass的一种，管理ModulePasses

3. FPPassManager，是ModulePass的一种，管理FunctionPasses

4. BBPassManagers，是FuctionPass的一种，管理BasicBlockPasses

### 从FunctionPassManager开始：

1. FunctionPassManager, PassManagerImpl: 管理FPPassManager，其中FunctionPassManagerImpl是一种PMTopLevelManager，可以对JIT提供接口

2. FPPassManager管理FunctionPasses

3. BBPassManagers，是FuctionPass的一种，管理BasicBlockPasses