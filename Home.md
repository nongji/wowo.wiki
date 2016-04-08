## 用户中心接口 [UserCenter](UserCenter)


|URL|描述|
|:-:|:-:|
|user/login|用户登录|
|user/signup|用户注册|
|user/xxx/detail|获取某用户详情, xxx为用户number|


## 农机管理 [MachineManagement](MachineManagement)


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
| 40004 | 用户输入有误 |
| 50001| 服务器内部错误 |

