# user相关API

## 1.用户登录接口

#### requestUrl:

        http://localtest.ejzhi.com/api/user/login.do

#### requestMethod:
        
        GET

#### requestParam:

<table>
<thead>
<tr>
<th style="text-align: left">字段名称</th>
<th style="text-align: left">必填</th>
<th style="text-align: left">说明</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left">phoneNumber</td>
<td style="text-align: left">是</td>
<td style="text-align: left">手机号</td>
</tr>
<tr>
<td style="text-align: left">password</td>
<td style="text-align: left">是</td>
<td style="text-align: left">密码</td>
</tr>
<tr>
<td style="text-align: left">imei</td>
<td style="text-align: left">是，h5时可不使用该参数</td>
<td style="text-align: left">登陆设备imei号码</td>
</tr>
<tr>
<td style="text-align: left">appType</td>
<td style="text-align: left">否，企业端登陆时为必传项</td>
<td style="text-align: left">登陆app 类型，1求职版，2企业版</td>
</tr>
</tbody>
</table>

#### responseData:

        {
            "code": 0,
            "dataMap": {
                "token": "app_7498ccb8-2b26-4586-9e73-20760e5d3ba3OxYX",
                "user":{
                    "userName": "songyule",
                    "headerUrl": "E://xxx/eee.jpg",
                    "id": 15,
					"isVip": 1,//0 不是 1是
                    "phoneNumber": "1234567890",
                    "school": "清华大学"
                    "objectId" : 875748493904948595,
                ｝,
                "isHaveQiye":true, //appType=2时返回该项
                "enterprise":{
                    "areaId": 3924,
                    "authClass": 0,
                    "authState": 0,
                    "cityId": 3924,
                    "createdDate": 1482126066000,
                    "id": 1,
                    "industryId": 0,
                    "isDelete": 0,
                    "latitude": 0,
                    "logoImageId": 0,
                    "longitude": 0,
                    "modifyDate": 1482980808000,
                    "name": "8821",//企业名称
                    "natureId": 0,
                    "provinceId": 3924,
                    "scaleId": 0,
                    "telephone": "",
                    "temObjectId": "585772f261ff4b006cac4b88",
                    "userId": 23
                }
            },
            "msg": ""
        }