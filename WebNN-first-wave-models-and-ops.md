| Op | SqueezeNetV1.1 [ONNX](https://github.com/onnx/models/tree/master/vision/classification/squeezenet) [TFLite](https://www.tensorflow.org/lite/guide/hosted_models) | MobileNetV2 [ONNX](https://github.com/onnx/models/tree/master/vision/classification/mobilenet) [TFLite](https://www.tensorflow.org/lite/guide/hosted_models) | ResNetV2 [ONNX](https://github.com/onnx/models/tree/master/vision/classification/resnet) [TFLite](https://www.tensorflow.org/lite/guide/hosted_models) | TinyYOLOV2 [ONNX](https://github.com/onnx/models/tree/master/vision/object_detection_segmentation/tiny_yolov2) [TFLite](https://github.com/intel/webml-polyfill/tree/master/examples/object_detection/model#for-tiny-yolo-models) | Remarks |
|----|----|----|----|----|----|
| Add | | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | Need to complete the [spec](https://webmachinelearning.github.io/webnn/#api-neuralnetworkcontext-add). |
| AveragePool |:heavy_check_mark: | | | |
| BatchNormalization | |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | TFLite models either fuse it into preceding conv2d or replace it by `mul` and `add`. Can we support it by `mul` and `add`? |
| Concat |:heavy_check_mark: | | | | |
| Conv |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | Need to support `groups` for MobileNetV2's depthwise conv2d. Will we add `groups` into `conv2d` or add `groupedConv2d` or `depthwiseConv2d`? |
| Gemm | | |:heavy_check_mark: | | Can it be covered by `matmul`?|
| GlobalAveragePool | |:heavy_check_mark: |:heavy_check_mark: | | Can it be covered by `AveragePool`? |
| LeakyRelu | | | |:heavy_check_mark: | TFLite models substitute it by `mul` and `maximum` as `y = mul((maximum(x, 0), alpha)`. As we have `mul`, will we define `maximum` instead? |
| MaxPool |:heavy_check_mark: | |:heavy_check_mark: |:heavy_check_mark: | |
| Mul | | | | :heavy_check_mark: | Need to complete the [spec](https://webmachinelearning.github.io/webnn/#api-neuralnetworkcontext-mul). |
| Relu |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | | As `relu` can be represented by `y = maximum(x, 0)`, can we define `maximum` instead? |
| Reshape |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | | |
| Softmax |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | | It is for post-processing and not included in ONNX models. |