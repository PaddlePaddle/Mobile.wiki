### What is TensorFlow Lite ?
TensorFlow Lite was proposed as a lightweight solution that focusses on mobile and other embedded devices. Using TensorFlow Lite on-device machine learning inference can be performed in an efficient manner. Efficiency here is measured in terms in terms of latency , size of the file and code footprint. Different techniques have been explored for achieving low latency: optimizing and tailoring kernels for mobile specifically, few pre-fused and pre-trained activations, and the proposal of quantized kernels that allow smaller and faster models.

### Why a mobile-specific library ?

In order to support fast inference and support machine learning processing (training and inference) on mobile and embedded devices, a light-weight framework is a necessity. There is also a need for:
- On-device real-time computer-vision.
- On-device spoken language understanding.
- Support for stronger user data privacy paradigms (user data resides strictly on-device).
- Serving ‘offline’ use cases when the device isn't connected to the internet.

To support the use cases mentioned above, a framework like TensorFlow Lite would be a requirement.

### Major contributions of TensorFlow Lite

TensorFlow Lite has the following new components on top of what TensorFlow supports:
1. A set of core operators, specifically tuned for mobile platforms (iOS and Android). These operators support both quantized an float operations and have few pre-fused activations to enhance accuracy. These can be used to create and run custom models. 
2. Custom operations can be defined in kernels by the developer.
3. A new model file format that uses the FlatBuffers format. FlatBuffers is an open-sourced cross-platform serialization library (similar to protocol buffers used in TensorFlow). FlatBuffers comes with few advantages over protocol buffers: no parsing step needed before accessing data, per-object memory allocation, lesser code footprint.
4. Mobile-optimized interpreter that focuses on making the speed and size of the app small. The interpreter uses static graph ordering, custom memory allocator and kernels that focus on making the loading, initialization and latency very efficient.
5. TensorFlow converter that converts TensorFlow models to the TensorFlow Lite model format.
6. Android Neural Networks library. This library can be leveraged for hardware acceleration if the device supports it.
7. Smaller in size. TensorFlow Lite is < 300KB in size when all operators are linked and <= 200KB when using only the operators needed for standard supported models (MobileNet and InceptionV3).
8. Java and C++ API support

### Architecture overview
![](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/lite/g3doc/TFLite-Architecture.jpg)


### Next Sections
1. Android Neural Network
2. FlatBuffers
3. TF for Poets

(author: srinetkavya)