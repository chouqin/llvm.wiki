% LLVM Complete Integer Project Report
% Qiping Li, Xiaojian Wang, Linchao Zhu


## Objective 

## Methods

### Legalize i128 and i256 types in `LegalizeIntegerTypes.cpp`

### Legalize v64i2 types

## Result

## Other Contributions

### Fix Bug of Bitcast

When doing bitcast from vectors of small element size in LLVM IR, we will get wrong results.

For example, `%a = bitcast <2 x i1><i1 0, i1 1> to i2` will set %a to 0 after bitcast.

The cause of this bug is that in LLVM, the above bitcast is accomplished by store and load. 
It first store the vector v2i1 to memory then load from memory as an i2 type. 
But during the `LegalizeVectorOps` phase, it will store each element of the vector separately. 
When the element size is smaller than 8 bits, as in our case i1, 
it will store each element in the **same** location. 
The code that cause this problem is at `LegalizeVectorOps.cpp::ExpandStore`:

```cpp
// Store Stride in bytes
unsigned Stride = ScalarSize/8;
// Extract each of the elements from the original vector
// and save them into memory individually.
SmallVector<SDValue, 8> Stores;
for (unsigned Idx = 0; Idx < NumElem; Idx++) {
  SDValue Ex = DAG.getNode(ISD::EXTRACT_VECTOR_ELT, dl,
   RegSclVT, Value, DAG.getConstant(Idx, TLI.getVectorIdxTy()));

  // This scalar TruncStore may be illegal, but we legalize it later.
  SDValue Store = DAG.getTruncStore(Chain, dl, Ex, BasePTR,
   ST->getPointerInfo().getWithOffset(Idx*Stride), MemSclVT,
   isVolatile, isNonTemporal, Alignment, TBAAInfo);

  BasePTR = DAG.getNode(ISD::ADD, dl, BasePTR.getValueType(), BasePTR,

         DAG.getConstant(Stride, BasePTR.getValueType()));

  Stores.push_back(Store);
}
```

If ScalarSize is less than 8, the Stride is 0, 
`ST->getPointerInfo().getWithOffset(Idx*Stride)` will always get the same offset.

To fix this bug, we first convert vector of small element size to an integer 
using *shift and or* before it is saved to the memory. 
Please see the `bitcast.patch` for details.

### Bug when Legalize Vector Loads


We found that `llc` will crash when compile the code below:

```cpp
%at = add i256 1000, 0
%t = bitcast i256 %at to <128 x i2> 
%tt = add <128 x i2> %t, %t
%dd = bitcast <128 x i2> %tt to <8 x i32>
%d = extractelement <8 x i32> %dd, i32 0
```

The cause of this problem is that LLVM uses load and store to
implement `bitcast`. When legalizing vector operations
in `LegalizeVectorOps.cpp`, it will legalize load operations for vectors
in function `VectorLegalizer::ExpandLoad`, As the comment in the code suggests:

```cpp
// When elements in a vector is not byte-addressable, we cannot directly
// load each element by advancing pointer, which could only address bytes.
// Instead, we load all significant words, mask bits off, and concatenate     
// them to form each element. Finally, they are extended to destination 
// scalar type to build the destination vector.
```

But when it computes offset of each element, it gets the offset in bytes(line 470):

```
Offset += LoadBytes;
```


Which should be computed in bits.

And the offset is used in bits(line 498):

```
Offset -= WideBits;
```

This will cause Offset to overflow to a very large unsigned integer.

### Problem of `emitGlobalConstantVector`

## Future Works