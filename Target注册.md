## 两个类

### TargetRegistry

TargetRegistry用来注册Target，通过调用它的`RegisterTarget`函数来完成Target的注册，同时，提供一个模板类用来调用：

```cpp

  //===--------------------------------------------------------------------===//

  /// RegisterTarget - Helper template for registering a target, for use in the
  /// target's initialization function. Usage:
  ///
  ///
  /// Target TheFooTarget; // The global target instance.
  ///
  /// extern "C" void LLVMInitializeFooTargetInfo() {
  ///   RegisterTarget<Triple::foo> X(TheFooTarget, "foo", "Foo description");
  /// }
  template<Triple::ArchType TargetArchType = Triple::UnknownArch,
           bool HasJIT = false>
  struct RegisterTarget {
    RegisterTarget(Target &T, const char *Name, const char *Desc) {
      TargetRegistry::RegisterTarget(T, Name, Desc,
                                     &getTripleMatchQuality,
                                     HasJIT);
    }

    static unsigned getTripleMatchQuality(const std::string &TT) {
      if (Triple(TT).getArch() == TargetArchType)
        return 20;
      return 0;
    }
  };
```

注册SparcTargetMachine的示例：

```cpp
Target llvm::TheSparcTarget;
Target llvm::TheSparcV9Target;

extern "C" void LLVMInitializeSparcTargetInfo() {
  RegisterTarget<Triple::sparc, /*HasJIT=*/ true>
    X(TheSparcTarget, "sparc", "Sparc");
  RegisterTarget<Triple::sparcv9, /*HasJIT=*/ true>
    Y(TheSparcV9Target, "sparcv9", "Sparc V9");
}
```

在注册好了Target之后，就可以通过`TargetRegistry::lookupTarget`得到注册的Target。

### Target

Target类用于在某一个特定的Target上注册函数，比如可以通过`RegisterTargetMachine`来注册创建TargetMachine的函数，
然后就可以用这个Target的`CreateTargetMachine`方法来创建TargetMachine。

同样的，Target类也提供了很多类模板以供方便地调用，比如`RegisterTargetMachine`：

```cpp
template<class TargetMachineImpl>
  struct RegisterTargetMachine {
    RegisterTargetMachine(Target &T) {
      TargetRegistry::RegisterTargetMachine(T, &Allocator);
    }

  private:
    static TargetMachine *Allocator(const Target &T, StringRef TT,
                                    StringRef CPU, StringRef FS,
                                    const TargetOptions &Options,
                                    Reloc::Model RM,
                                    CodeModel::Model CM,
                                    CodeGenOpt::Level OL) {
      return new TargetMachineImpl(T, TT, CPU, FS, Options, RM, CM, OL);
    }
  };
```

在Sparc中往Target上注册方法：

```cpp
extern "C" void LLVMInitializeSparcTarget() {
  // Register the target.
  RegisterTargetMachine<SparcV8TargetMachine> X(TheSparcTarget);
  RegisterTargetMachine<SparcV9TargetMachine> Y(TheSparcV9Target);
}
```

## 注册Target和往Target中注册方法发生的时间：

在程序初始化时，会初始化所有的Target，并对所有的Target注册方法，比如在llc.cpp中：

```cpp
  // Initialize targets first, so that --version shows registered targets.
  InitializeAllTargets();
  InitializeAllTargetMCs();
  InitializeAllAsmPrinters();
  InitializeAllAsmParsers();
```

而具体的初始化方法又会分别调用这个Target的注册方法，比如`InitializeAllTargets`:

```cpp
inline void InitializeAllTargets() {
    // FIXME: Remove this, clients should do it.
    InitializeAllTargetInfos();

#define LLVM_TARGET(TargetName) LLVMInitialize##TargetName##Target();
#include "llvm/Config/Targets.def"
  }
```

相应的`llvm/Config/Targets.def`：

```cpp
#ifndef LLVM_TARGET
#  error Please define the macro LLVM_TARGET(TargetName)
#endif

LLVM_TARGET(AArch64)
LLVM_TARGET(ARM)
LLVM_TARGET(CppBackend)
LLVM_TARGET(Hexagon)
LLVM_TARGET(Mips)
LLVM_TARGET(MSP430)
LLVM_TARGET(NVPTX)
LLVM_TARGET(PowerPC)
LLVM_TARGET(R600)
LLVM_TARGET(Sparc)
LLVM_TARGET(SystemZ)
LLVM_TARGET(X86)
LLVM_TARGET(XCore)


#undef LLVM_TARGET
```

同样的，往各个Target中注册方法的函数也会被调用。