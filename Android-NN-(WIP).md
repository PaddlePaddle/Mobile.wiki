## What is Android Neural Networks API
The Android Neural Networks API (NNAPI) is an Android C API designed for running computationally intensive operations for machine learning on mobile devices. NNAPI is designed to provide a base layer of functionality for higher-level machine learning frameworks (such as TensorFlow Lite, Caffe2, or others) that build and train neural networks. The API is available on all devices running Android 8.1 (API level 27) or higher.

Key Features:
1. NNAPI supports inferencing by applying data from Android devices to previously trained, developer defined models.
2. Apps typically would not use NNAPI directly, but would instead directly use higher-level machine learning frameworks. For example, Android apps could use PaddlePaddle mobile, which will internally use NNAPI to perform hardware-accelerated inference operations on supported devices.
3. Based on App requirements and the hardware capability on the Android device, NNAPI can distribute computation on the following on-device processors:
    * dedicated neural networks hardware
    * Graphic Processing Units (GPU)
    * Digital Signal Processing Unit (DSP)
4. For devices that lack a specialized vendor driver, the NNAPI runtime relies on optimized code to execute requests on the CPU.

## Architecture
![](https://developer.android.com/ndk/images/nnapi/nnapi_architecture.png)