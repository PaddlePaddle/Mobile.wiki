- [Architecture](#architecture)
- [C++ API](#c-api)
- [Optimization](#optimization)
- [How to Integrate Android Neural Networks API]()


## Architecture
- Architecture Introduction
  
  See the architecture graph: https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/lite
  ![](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/g3doc/TFLite-Architecture.jpg)
  - Lite Converter
    Also called freeze Graph, it will merge the checkpoint values with the graph structure.
  - Android APP
    - Jave API
    - C++ API
    - Interpreter: The main executive engines
    - Android Neural Network API.

- What is the relationship between TensorFlow and TfLite?

  There is no relationship between TensorFlow and TfLite. TfLite is another lightweight inference framework.
## C++ API
### [Programing Model](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/g3doc/apis.md)
The simple usage is as follows:
```cpp
// 1. Load Model
tflite::FlatBufferModel model(path_to_model);

// 2. Init and Build Interpreter
tflite::ops::builtin::BuiltinOpResolver resolver;
std::unique_ptr<tflite::Interpreter> interpreter;
tflite::InterpreterBuilder(*model, resolver)(&interpreter);

// 3. Resize input tensors, if desired.
// Allocate Tensors and fill `input`.
interpreter->AllocateTensors();
float* input = interpreter->typed_input_tensor<float>(0);

// 4. Inference
interpreter->Invoke();

// 5. Read the output
float* output = interpreter->type_output_tensor<float>(0);
```
### Operator Pruning and BuiltinOpResolver
- [BuiltinOpResolver](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/kernels/register.h#L26) 
   - The regular usage will require the developer to use the BuiltinOpResolver, which has [many operators](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/kernels/register.cc#L51).
- Operator pruning
  - [Users can rewrite other OpResolver to prune the operators.](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/kernels/register.cc)
### Interpreter && InterpreterBuilder

## Optimization 
  - Optimizing the kernels
     - NEON
     - multi-threads
     - All the kernel available support int8 and float32
  - Pre-fused activations: for example, pre-fuse bias adding and activation: https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/kernels/internal/optimized/optimized_ops.h#L281
  - use [FlatBuffers](https://github.com/google/flatbuffers) instead `protobuf-lite` to serialize.
  - There is a separate optimization for mobilenet
https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/lite/kernels/internal/optimized
  - a simple arena memory management
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/simple_memory_arena.h
  - NHWC data format
## Performance