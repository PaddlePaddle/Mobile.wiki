## What is Android Neural Networks API
The Android Neural Networks API (NNAPI) is an Android C API designed for running computationally intensive operations for machine learning on mobile devices. NNAPI is designed to provide a base layer of functionality for higher-level machine learning frameworks (such as TensorFlow Lite, Caffe2, or others) that build and train neural networks. The API is available on all devices running Android 8.1 (API level 27) or higher.

## Architecture
![](https://developer.android.com/ndk/images/nnapi/nnapi_architecture.png)

1. NNAPI supports inferencing by applying data from Android devices to previously trained, developer defined models.
2. Apps typically would not use NNAPI directly, but would instead directly use higher-level machine learning frameworks. For example, Android apps could use PaddlePaddle mobile, which will internally use NNAPI to perform hardware-accelerated inference operations on supported devices.
3. Based on App requirements and the hardware capability on the Android device, NNAPI can distribute computation on the following on-device processors:
    * dedicated neural networks hardware
    * Graphic Processing Units (GPU)
    * Digital Signal Processing Unit (DSP)
4. For devices that lack a specialized vendor driver, the NNAPI runtime relies on optimized code to execute requests on the CPU.

## Neural Networks API Programming Model

The following diagram shows the basic programming flow

![](https://developer.android.com/ndk/images/nnapi/nnapi_flow.png)

The NNAPI has 4 main abstractions:
1. [Model](https://developer.android.com/ndk/reference/group___neural_networks.html#ga4ce6f20a94d3a2de47fa5a810feeb9a4): A model is a computational graph that defines the computations. Model creation is a synchronous process.  Once a model is created successfully, it can be reused across threads and compilations.
2. [Compilation](https://developer.android.com/ndk/reference/group___neural_networks.html#gaaea7d6481c0077bf9547fdb887b55fe6): Represents a configuration for compiling an NNAPI model into lower-level code. Creating a compilation is a synchronous operation, but once successfully created, it can be reused across threads and executions. 
3. [Memory](https://developer.android.com/ndk/reference/group___neural_networks.html#ga9a6b7719f0613ba9e2c93cffd97ebfc0):  Represents shared memory, memory mapped files, and similar memory buffers. Memory buffers are used by the NNAPI runtime for efficient transfer of data to drivers. Typically, an app creates one shared memory buffer that contains every tensor needed to define the model.
4. [Execution](https://developer.android.com/ndk/reference/group___neural_networks.html#gace4c4f3201c32eba9d18850e86dea33b): This is an interface that is used for applying the NNAPI model to user data and get results.  Execution is an asynchronous operation. Multiple threads can wait on the same execution. When the execution completes, all threads will be released.