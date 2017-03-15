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
</tbody>
</table>

#### responseData:

        {
            "code": 0,
            "dataMap": {
                "token": "app_7498ccb8-2b26-4586-9e73-20760e5d3ba3OxYX",
            },
            "msg": "登录成功"
        }