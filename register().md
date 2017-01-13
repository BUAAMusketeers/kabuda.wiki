# 函数名：register() 用户注册函数
# 传入参数：
##  username
* 类型：string
* 说明：用户名，length>0&&length<50，用户名可重复

##  password
* 类型：string
* 说明：用户密码，length>=6&&length<=16

##  phoneNumer
* 类型：string
* 说明：用户手机号，length==11，标识不能重复

##  sex
* 类型：int
* 说明：用户性别，0代表女性，1代表男性

##  ifDriver
* 类型：int
* 说明：是否为驾驶员，0代表不是，1代表是

##  model
* 类型：string
* 说明：驾驶的机型，为多种机型model其ID的拼接，如"112,113"。ifDriver为1的时候，model不能为空，最多可以选择5中驾驶机型

##  driving_age
* 类型：int
* 说明：驾驶年龄，ifdriver为1时，不能为空

##  location
* 类型：string
* 说明：地址，为location表的id，ifdriver为1时不能为空

##  headPotrait
* 类型：Image
* 说明：用户头像，为上传的图片，可以为空

# 返回参数

##  success
* 类型：Boolean
* 说明：true代表注册成功，false代表注册失败

##  error
* 类型：string
* 说明：错误信息
