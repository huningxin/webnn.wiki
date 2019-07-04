| ONNX Op | MobileNetV2 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/mobilenet)) | MobileNetV2 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | SqueezeNet1.1 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/squeezenet)) | SqueezeNet ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | ResNet50V2 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/resnet)) | InceptionV4 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | TinyYOLOV2 (ONNX) | SSD MobileNetV1 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | PoseNet ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | DeepLabV3 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) |
|---------|---------------------|-----------------------|---------------------|-----------------------|---------------------|-----------------------|--------------------|---------------------------|------------------|---------------------|
| [Add](https://github.com/onnx/onnx/blob/master/docs/Operators.md#Add) | :heavy_check_mark: | :heavy_check_mark: | | | :heavy_check_mark: | | | | | |
| [AveragePool](https://github.com/onnx/onnx/blob/master/docs/Operators.md#averagepool) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | | |
| [BatchNormalization](https://github.com/onnx/onnx/blob/master/docs/Operators.md#batchnormalization) | :heavy_check_mark: | | | | :heavy_check_mark: | | | | | |
| [Clip](https://github.com/onnx/onnx/blob/master/docs/Operators.md#clip) | | :heavy_check_mark: (RELU6) | | | | | | | | |
| [Concat](https://github.com/onnx/onnx/blob/master/docs/Operators.md#concat) | | | :heavy_check_mark: | :heavy_check_mark: | | | | | | |
| [Conv](https://github.com/onnx/onnx/blob/master/docs/Operators.md#conv) | :heavy_check_mark: | :heavy_check_mark: (CONV_2D & DEPTHWISE_CONV_2D) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | | |
| [Gemm](https://github.com/onnx/onnx/blob/master/docs/Operators.md#gemm) | | | | | :heavy_check_mark: | | | | | |
| [LeakyRelu](https://github.com/onnx/onnx/blob/master/docs/Operators.md#leakyrelu) | | | | | | | | | | |
| [MaxPool](https://github.com/onnx/onnx/blob/master/docs/Operators.md#maxpool) | | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | | |
| [Relu](https://github.com/onnx/onnx/blob/master/docs/Operators.md#relu) | :heavy_check_mark: | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | | |
| [Reshape](https://github.com/onnx/onnx/blob/master/docs/Operators.md#reshape) | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | | |
| [Resize](https://github.com/onnx/onnx/blob/master/docs/Operators.md#resize) | | | | | | | | | | |
| [Sigmoid](https://github.com/onnx/onnx/blob/master/docs/Operators.md#sigmoid) | | | | | | | | | | |
| [Softmax](https://github.com/onnx/onnx/blob/master/docs/Operators.md#softmax) | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark: | | | | | |

* SqueezeNet1.1 (ONNX) ignores the Dropout op
