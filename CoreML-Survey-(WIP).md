## Introduction

[CoreML](https://developer.apple.com/documentation/coreml) is Apple's framework that allows developers to integrate trained machine learning models in their applications. CoreML itself builds on top of low-level primitives such as [Accelerate](https://developer.apple.com/documentation/accelerate) and [BNNS](https://developer.apple.com/documentation/accelerate/bnns) and [Metal Performance Shaders](https://developer.apple.com/documentation/metalperformanceshaders). 

## Architecture 

![](https://docs-assets.developer.apple.com/published/bc34b3e6c2/db81e861-1e06-4d14-8915-90707d9b114c.png) 

## CoreML Model

CoreML requires that machine learning models are supplied in a specified format called the ML Model format (models with a .mlmodel file extension). This specification is defined in **protobuf**. This specification can be found in  the file [Model.proto](https://github.com/apple/coremltools/blob/master/mlmodel/format/Model.proto). CoreML model can be of various types. For our purpose, the most important type is the NeuralNetwork type. The protobuf message for this is defined in [NeuralNetwork.proto](https://github.com/apple/coremltools/blob/master/mlmodel/format/NeuralNetwork.proto). 

Apple provides several popular, open source [models](https://developer.apple.com/machine-learning/) that are already in the Core ML model format. 

### Model Conversion
If a machine learning model is created and trained using a third-party machine learning tool, then it needs to be converted to the Core ML model format. Apple provides a python package called [coremltools](https://github.com/apple/coremltools) for creating, examining, and testing models in the .mlmodel format. The deep learning frameworks currently supported by *coremltools* are:
1. Caffe v1
2. Keras 1.2.2+

### How can PaddlePaddle be used with Core ML
If we wish to integrate PaddlePaddle with Core ML, then we will have to write a custom Conversion tool for converting PaddlePaddle model to CoreML .mlmodel format. There is no tutorial on how to write such custom conversion tools. We can rely on the open source converters written for [Caffe](https://github.com/apple/coremltools/tree/master/caffeconverter) and [Keras](https://github.com/apple/coremltools/tree/master/coremltools/converters/keras). 