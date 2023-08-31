**Brief Description:**

- Query SMS record by messageid individually

**Request Method:**
- URL:`http://api2.nxcloud.com/api/sms/get`
- Method:`POST`
- Content-Type:`application/x-www-form-urlencoded`

**Parameters:** 

|Parameter|Required|Type|Description|
|:----    |:---|:----- |:-----   |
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

|Parameter|Type|Description|
|:-----  |:-----|:-----|
|code |string   |Interface return value|
|senderid |string  |SMS senderid |
|body |string   |SMS content |
|phone |string   |Target number with country code |
|msgid |string   |SMS id |
|delivery_status |string   |Submission status |
|billing_size |number   |Billing count |
|billing_price |number   |Billing unit price |
|date |string   |Send date |
|delivery_time |string   |DR date |
|billing_status |string   |Billing status |
|network |string   |Operator |
|dr |string   |Operator receipt |  

 **Remarks** 

- Error codes

|code|Description|
|:----- |:-----|
|0 |success | 
|1|params invalid |
|2 |keys invalid | 
|3 |Only recent 31 days | 