[车辆列表获取](#url-cargetcarlist---post)

[品牌列表获取](#url-cargetbrandlist---post)

[机型列表获取](#url-cargetmodellist---post)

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
              {
                  "id": 10,
                  "usedHours": 400,
                  "vehicleAge": 2015,
                  "tonnage": 20,
                  "sellPrice": 52.4,
                  "location": "北京",
                  "updateDate": "2016-03-11"
              },
              {
                  "id": 10,
                  "usedHours": 400,
                  "vehicleAge": 2015,
                  "tonnage": 20,
                  "sellPrice": 52.4,
                  "location": "北京",
                  "updateDate": "2016-03-11"
              }
         ]
    }
}
```

### url: /car/getBrandList   `POST`
品牌列表获取

参数：无

成功返回：
```json
{
    "status": 1000,
    "message": "success",
    "data": {
        "A": ["xxx", "xxx", "xxx"],
        "B": ["XXX", "xxx", "xxx", "xx"],
        "....":,
        "Z": ["xxx", "xxx"]
    }
}
```

### url: /car/getModelList   `POST`
机型列表获取

参数：无

成功返回：
```json
{
    "status": 1000,
    "message": "success",
    "data": {
        "A": ["xxx", "xxx", "xxx"],
        "B": ["XXX", "xxx", "xxx", "xx"],
        "....":,
        "Z": ["xxx", "xxx"]
    }
}
```
