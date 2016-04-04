## [用户中心接口](https://github.com/nongji/wowo/wiki/%E7%94%A8%E6%88%B7%E4%B8%AD%E5%BF%83%E6%8E%A5%E5%8F%A3)


|URL|描述|
|:-:|:-:|
|user/login|用户登录|
|user/signup|用户注册|
|user/xxx/detail|获取某用户详情, xxx为用户number|


## 通用数据格式定义


#### Request


请求统一使用`JSON`格式, 具体内容参见各接口.


#### Response

响应结果以`JSON`格式返回, 通用格式如下, 一级key包含`code`, `msg`, 和`data`, 具体返回结果参见各接口.

```
{
    "code": 0,    // 全局返回码
    "msg": "OK",  // 消息描述
    "data": {     // 数据内容
        "":""
    }
}
```

#### 返回码定义

|返回码|说明|
|:-:|:-:|
| -1 |系统繁忙，请稍候再试|
| 0 |请求成功|
| 40001 | 无效的authToken|
| 40002 | 没有权限 |
| 40003 | 资源不存在或已被移除 |
| 50001| 服务器内部错误 |