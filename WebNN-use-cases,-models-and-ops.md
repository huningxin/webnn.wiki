## Use cases and networks
| Use case | Network |
|----------|--------|
| Image classification | MobileNet, SqueezeNet, ResNet, Inception |
| [Object/Person detection](https://webmachinelearning.github.io/webnn/#usecase-person-detection) | TinyYOLO, SSD |
| [Semantic Segmentation](https://webmachinelearning.github.io/webnn/#usecase-segmentation) | DeepLab |
| [Skeleton Detection](https://webmachinelearning.github.io/webnn/#usecase-skeleton-detection) | PoseNet |

## Network/Models and ops
| ONNX Op | MobileNetV2 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/mobilenet)) | MobileNetV2 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | SqueezeNet1.1 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/squeezenet)) [4] | SqueezeNet ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | ResNet50V2 ([ONNX](https://github.com/onnx/models/tree/master/models/image_classification/resnet)) | InceptionV4 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | TinyYOLOV2 ([ONNX](https://github.com/onnx/models/tree/master/tiny_yolov2)) [6] | SSD MobileNetV1 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) [7] | PoseNet ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) | DeepLabV3 ([TFLite](https://www.tensorflow.org/lite/guide/hosted_models)) |
|---------|---------------------|-----------------------|---------------------|-----------------------|---------------------|-----------------------|--------------------|---------------------------|------------------|---------------------|
| [Add](https://github.com/onnx/onnx/blob/master/docs/Operators.md#Add) | :heavy_check_mark: | :heavy_check_mark: | | | :heavy_check_mark: | | | | | :heavy_check_mark: |
| [AveragePool](https://github.com/onnx/onnx/blob/master/docs/Operators.md#averagepool) | :heavy_check_mark: [1] | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | :heavy_check_mark: |
| [BatchNormalization](https://github.com/onnx/onnx/blob/master/docs/Operators.md#batchnormalization) | :heavy_check_mark: | | | | :heavy_check_mark: | | :heavy_check_mark: | | | |
| [Clip](https://github.com/onnx/onnx/blob/master/docs/Operators.md#clip) | | :heavy_check_mark: [2] | | | | | | :heavy_check_mark: [2] | :heavy_check_mark: [2] | :heavy_check_mark: [2] |
| [Concat](https://github.com/onnx/onnx/blob/master/docs/Operators.md#concat) | | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [Conv](https://github.com/onnx/onnx/blob/master/docs/Operators.md#conv) | :heavy_check_mark: | :heavy_check_mark: [3] | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: [3] | :heavy_check_mark: [3] | :heavy_check_mark: [3] |
| [Gemm](https://github.com/onnx/onnx/blob/master/docs/Operators.md#gemm) | | | | | :heavy_check_mark: | :heavy_check_mark: [5] | | | | |
| [LeakyRelu](https://github.com/onnx/onnx/blob/master/docs/Operators.md#leakyrelu) | | | | | | | :heavy_check_mark: | | | |
| [MaxPool](https://github.com/onnx/onnx/blob/master/docs/Operators.md#maxpool) | | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | |
| [Relu](https://github.com/onnx/onnx/blob/master/docs/Operators.md#relu) | :heavy_check_mark: | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | |
| [Reshape](https://github.com/onnx/onnx/blob/master/docs/Operators.md#reshape) | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | :heavy_check_mark: | | |
| [Resize](https://github.com/onnx/onnx/blob/master/docs/Operators.md#resize) | | | | | | | | | | :heavy_check_mark: [8] |
| [Sigmoid](https://github.com/onnx/onnx/blob/master/docs/Operators.md#sigmoid) | | | | | | | | :heavy_check_mark: | | |
| [Softmax](https://github.com/onnx/onnx/blob/master/docs/Operators.md#softmax) | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | | | |

Notes:
1. [GlobalAveragePool](https://github.com/onnx/onnx/blob/master/docs/Operators.md#GlobalAveragePool) op of ONNX
2. **RELU6** op of [TFLite](https://www.tensorflow.org/lite/guide/ops_compatibility#tensorflow_lite_operations)
3. **CONV_2D** and **DEPTHWISE_CONV_2D** op of [TFLite](https://www.tensorflow.org/lite/guide/ops_compatibility#tensorflow_lite_operations)
4. Ignore [Dropout](https://github.com/onnx/onnx/blob/master/docs/Operators.md#Dropout) op of ONNX
5. **FULLY_CONNECTED** op of [TFLite](https://www.tensorflow.org/lite/guide/ops_compatibility#tensorflow_lite_operations)
6. Ignore **ImageScalar** op of ONNX
7. Ignore **TFLite_Detection_PostProcess** op of TFLite
8. **RESIZE_BILINEAR** op of [TFLite](https://www.tensorflow.org/lite/guide/ops_compatibility#tensorflow_lite_operations)

## Covered TFLite ops
| TFLite Op | ONNX Op |
|-----------|------------------|
| ADD | Add |
| AVERAGE_POOL_2D | AveragePool |
| CONCATENATION | Concat |
| CONV_2D | Conv |
| DEPTHWISE_CONV_2D | Conv |
| FULLY_CONNECTED | Gemm |
| LEAKY_RELU | LeakyRelu |
| LOGISTIC | Sigmoid |
| MAX_POOL_2D | MaxPool |
| RELU | Relu |
| RELU6 | Clip |
| RESHAPE | Reshape |
| RESIZE_BILINEAR | Resize |
| SOFTMAX | Softmax |