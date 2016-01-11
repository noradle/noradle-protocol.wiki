FastCGI frame 组成和 noradle 比较

* version: noradle frame 没有 version，但是 noradle 打算在握手信息中增加 version，确保各个通信节点直接协议版本兼容
* type: frame 类型，noradle 有，head/body/end，响应额外还有 session。
* request ID: noradle 对应有 slot ID，只标识在途中的请求，处理完的包括异常的请求不占用ID
* padding 相关：noradle 目前没有 padding 信息，因为还不能证明存在 padding 处理会更快