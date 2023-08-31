
    
**Brief Description:** 
- Email verification code receipt (DR) push

**Request URL:**  
- Http interface address for DR push (provided by the user)
- For example:`http://106.15.34.94:8989/email/callback`
  
**Request Method:**
- POST

**Parameters:** 
###### **Headers:** 
|Parameter Name|Parameter Value|Required|Type|Description|
|:----    |:---|:----- |:-----   |:-----   |
|Content-Type |application/json  | Yes  |   |   |  |
###### **Body:** 
|Parameter Name|Type|Required|Description|
|:----    |:---|:----- |:-----   |
|messageId |string  |Yes   |  Email ID |
|sender |string  |Yes   |  Sender email |
|receiver |array  |Yes   |  Receiver email |
|price |string  |Yes   |  Unit price |
|result |string  |Yes   |  Status: DELIVRD/UNDELIV |
|sendTime |string  |Yes   |  yyyy-MM-dd HH:mm:ss |


 **Return Parameter Descriptions** 

|Parameter Name|Type|Required|Description|
|:----    |:---   |:-----   |:-----   |
| |string  |  No | success/failure |
