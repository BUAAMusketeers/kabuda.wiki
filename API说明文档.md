# 1. 基本API：
## 1.1  登录函数
函数名： toLogin
传入参数：string phone，string password，都不能为空
返回参数：success：true代表登录成功，false代表登录失败
         User：user实体类
         Error：错误信息
## 1.2  注册函数
函数名： register 
传入参数：string username（用户名，length>0&&length<50，用户名可重复）
         string password（用户密码，length>=6&&length<=16）
         string phoneNumer（用户手机号，length==11，标识不能重复）
         int sex（用户性别，0代表女性，1代表男性）
         int ifDriver（是否为驾驶员，0代表不是，1代表是）
         string model （驾驶的机型，为多种机型model其ID的拼接，如112,113。ifDriver为1的时候，model不能为空，最多可以选择5中驾驶机型）
         Int driving_age（驾驶年龄，ifdriver为1时，不能为空）
         String location （地址，为location表的id，ifdriver为1时不能为空）
         Image headPotrait（用户头像，为上传的图片，可以为空）
返回参数：success：true代表注册成功，false代表注册失败
         Error：错误信息
## 1.3 获取机型列表函数
函数名：getModelList
传入参数：无
返回参数：ModelList（model类的一个list）
## 1.4 判断手机号是否存在
函数名：isPhoneExist
传入参数：string phoneNumber（长度为11，不能为空）
返回参数：isPhoneExist（true 表示号码存在，false表示号码不存在）

  
