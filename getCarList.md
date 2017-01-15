### url: /car/getCarList   `POST`
车辆列表获取

参数：

参数|类型|说明|是否必须
:--:|:--:|:--:|:--:
city|int|城市|是
brand|int|品牌|是
type|int|机型|是
sort|int|排序方式|是
limit|int|每一页数量|是
page|int|第几页|是
keyword|string|关键字|是


成功返回：
```json
{
    "status": 1000,
    "message": "success",
    "result": {
         "total": 120,
         "data": [
              
         ]
    }
}
```


