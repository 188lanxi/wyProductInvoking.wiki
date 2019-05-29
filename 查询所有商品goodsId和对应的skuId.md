### 接口说明：
查询所有商品的goodsId和对应的skuId

接口地址：queryAllGoodsIdAndSkuId

### 请求参数：
| 参数名称  | 参数类型 | 是否必须 | 描述                | 备注 |
| --------- | -------- | -------- | ------------------- | ---- |
| appKey    | String   | Y        | 蓝喜分发的appKey    |      |
| channelId | String   | Y        | 蓝喜分发的channelId |      |
| page      | Integer  | N        | 页码,不传默认为1，一页30条数据|      |
| sign      | String   | Y        | 签名                |      |

### 正常响应示例
{

  "goodsInfos": [

    {

      "goodsId": "1040000",           -- goodsId

      "skuIdList": [

        "1042001"                     --skuId

      ],

      "supplyChannel": "10002",       --供应商编号

      "supplyName": "网易严选"         --供应商名称

    }

  ],

  "recCode": 200,                     --返回状态码 

  "recMsg": "成功"，                   --信息描述
  
  "pageCount": 125,                   --共几页数据

  "total": 3756,                   --共几条数据
}

### 异常响应示例：
{

  "recCode": -101,

  "recMsg": "参数缺失"

}

### 响应参数说明
| 名称       | 类型   | 描述         | 备注                                            |
| ---------- | ------ | ------------ | ----------------------------------------------- |
| goodsInfos | String | 商品编号信息 | JSON格式 goodsInfo的一个列表  goodsInfo定义如下 |
| recCode    | int    | 状态码       |                                                 |
| recMsg     | String | 响应信息     |                                                 |
| pageCount  | Integer| 页数         |                                                 |
| total      | Integer| 条数     |                                                 |

### goodsInfo
| 名称          | 类型   | 描述          | 备注                  |
| ------------- | ------ | ------------- | --------------------- |
| supplyChannel | String | 供应商编号    |                       |
| supplyName    | String | 供应商名称    |                       |
| goodsId       | String | 商品goodsId   |                       |
| skuIdList     | String | 下属skuId集合 | JSON格式 List<String> |