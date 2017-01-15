### url: /login   `POST`
列表获取

参数：

参数|类型|说明|是否必须
:--:|:--:|:--:|:--:
city|int|id|是
brand|int|id|是
type|int|id|是
sort|int|ss|是
limit|int |22|是
page|int|ss|是
keyword|string|关键字|是


成功返回：
```json
{
    "status": 1000,
    "message": "success",
    "result": {
         "total":23,
         data[];
         
    }
}
```

错误返回：
```json
{
    "status": 1001,
    "message": "用户名不存在"
}
```

### url: /register   `POST`
用户注册

参数：

参数|类型|说明|是否必须
:--:|:--:|:--:|:--:
phoneNumber|string|手机号码|是
password|string|密码|是
name|string|用户姓名|是
sex|int|性别|是
isDriver|int|是否为驾驶员|是
model|string|驾驶机型|可选
price|int|驾驶员价格|可选
drivingAge|int|驾龄|可选
location|string|驾驶员地址|可选

成功返回：
```json
{
    "status": 1000,
    "message": "success"
}
```

错误返回：
```json
{
    "status": 1001,
    "message": "用户名已存在"
}
```

### url: /user/changePassword    `POST`
修改密码

参数：

参数|类型|说明|是否必须
:--:|:--:|:--:|:--:
oldPassword|string|旧密码|是
newPassword|string|新密码|是

成功返回：
```json
{
    "status": 1000,
    "message": "success"
}
```
