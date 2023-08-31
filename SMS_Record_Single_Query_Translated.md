**Brief Description:**

- Query SMS record by messageid individually

**Request Method:**
- URL:`http://api2.nxcloud.com/api/sms/get`
- Method:`POST`
- Content-Type:`application/x-www-form-urlencoded`

**Parameters:** 

|Parameter|Required|Type|Description|
|:----    |:---|:----- |-----   |
|appkey   |Yes|string |SMS application appkey  |
|secretkey   |Yes|string |SMS application secretkey  |
|date   |Yes|string |Date (yyyyMMdd)  |
|messageid   |Yes|string |messageid returned when requesting the SMS sending interface |

**Request Example:**
```shell
curl --location --request POST 'http://api2.nxcloud.com/api/sms/ge' \
--data-urlencode 'appkey=asdf' \
--data-urlencode 'secretkey=qwer' \
--data-urlencode 'date=20230202' \
--data-urlencode 'messageid=qwer1234567890'
```

**Return Example**

``` 
{
    "code": "0",
    "row": {
        "billing_size": 1,
        "date": "2021-06-28 09:00:00",
        "senderid": "666",
        "phone": "6288888888888",
        "delivery_time": "2021-06-28 09:00:00",
        "billing_price": 0.0,
        "msgid": "xxxxxxxxxxxxxxxxxxxxxxxx",
        "billing_status": "No",
        "body": "hello, your code is 888888",
        "delivery_status": "Success",
        "dr": "DELIVRD",
        "network": "PT TELEKOMUNIKASI SELULAR"
    }
}
```

 **Return Parameter Description** 

|Parameter|Type|Parameter|Description|
|:-----  |:-----|:-----|:-----|
|code |string   | 接口返回值|Interface return value|
|senderid |string  |短信senderid |SMS senderid |
|body |string   |短信内容 |SMS content |
|phone |string   |目标号码, 带国家号 |Target number with country code |
|msgid |string   |短信id |SMS id |
|delivery_status |string   |提交状态 |Submission status |
|billing_size |number   |计费条数 |Billing count |
|billing_price |number   |计费单价 |Billing unit price |
|date |string   |发送日期 |Send date |
|delivery_time |string   |dr日期 |DR date |
|billing_status |string   |计费状态 |Billing status |
|network |string   |运营商 |Operator |
|dr |string   |运营商回执 |Operator receipt |  

 **Remarks** 

- Error codes

|code|说明|
|:----- |:-----|
|0 |success | 
|1|params invalid |
|2 |keys invalid | 
|3 |Only recent 31 days | 