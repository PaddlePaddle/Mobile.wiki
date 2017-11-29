## Introduction

[CoreML](https://developer.apple.com/documentation/coreml) is Apple's framework that allows developers to integrate trained machine learning models in their applications. CoreML itself builds on top of low-level primitives such as [Accelerate](https://developer.apple.com/documentation/accelerate) and [BNNS](https://developer.apple.com/documentation/accelerate/bnns) and [Metal Performance Shaders](https://developer.apple.com/documentation/metalperformanceshaders). 

## Architecture 

![](https://docs-assets.developer.apple.com/published/bc34b3e6c2/db81e861-1e06-4d14-8915-90707d9b114c.png) 

## CoreML Model

CoreML requires that machine learning models are supplied in a specified format called the ML Model format (models with a .mlmodel file extension). This specification is defined in **protobuf**. This specification can be found in  the file [Model.proto](https://github.com/apple/coremltools/blob/master/mlmodel/format/Model.proto). CoreML model can be of various types. For our purpose, the most important type is the NeuralNetwork type. The protobuf message for this is defined in [NeuralNetwork.proto](https://github.com/apple/coremltools/blob/master/mlmodel/format/NeuralNetwork.proto).  