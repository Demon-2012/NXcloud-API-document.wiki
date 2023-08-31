Brief Description:

- SMS Uplink via DID number

Request URL:
- Customer SMS uplink push address: Provided by the customer, the customer interface must be written in the following format
- Example: http://did.nxcloud.com/didsms/smsUpPushTest
- This push address will also serve as the receipt push address after the SMS downlink

Request Method:
- POST, submitted in HTTP FORM format
- Content-Type: application/x-www-form-urlencoded

Parameters:

|Parameter Name|Required|Type|Description|
|:---- |:---|:----- |----- |
|messageId |Yes|string |SMS id |
|type |Yes|string |SMS type: 0 uplink, 1 downlink |
|toPhone |Yes|string |Number receiving the SMS (DID number) |
|fromPhone |Yes|string |Number sending the SMS |
|content |Yes|string |Received SMS content |
|size |Yes|string |Billing count |
|price |Yes|string |Unit price |
|receiveTime |Yes|string |Reception time |
|smsStatus |Yes|string |SMS status DELIVRD (arrived) \ UNDELIVR (not arrived) |

Push Example
DELIVRD

User Return Value
Successful return string: success
Failed return string: error