**Brief Description:** 

- Used for real-time callback of predictive dialing information

**Push Request URL:** 
- Provides callback push
  
**Request Method:**
- POST 

**Push Parameters:** 

|Parameter Name|Required|Type|Description|
|:----    |:---|:----- |-----   |
|type     |Yes  |int | Category, 1 agent status 2 phone call status    |
|callid     |Yes  |int | Access number    |
|sipid     |No  |string | Agent phone ID    |
|username     |No  |string | Agent phone name    |
|agentid |No  |string | Agent UUID    |
|state     |Yes  |int | Status code 0: Agent hangs up, 1: Create call, 2: Agent waits for call, 3: Call connected, 4: Call ended   |
|info     |Yes  |string | Status information 0: Seats hung up, 1: Phone calling, 2: Seats ready, 3: Phone seats answer  4： Phone seats hungup   |
|time     |Yes  |string | Status time (Unix timestamp)    |
|callphone     |No  |string | Called number    |
|uuid     |No  |string | UUID    |  

 **Push JSON Parameter Example**
 ``` 
{"info":"Seats ready","time":"1558677726435364","callid":"104906","type":1,"agentid":"88e64026-d56b-4dc5-829c-7a7a9f2a1485","state":2,"sipid":"1049002","username":"6122312312"} 
{"info":"Phone answer","time":"1558677793395365","uuid":"5c6f5869-752d-46fd-8ac0-797f83222279","state":3,"type":1,"callid":"104906","callphone":"812345613","agentid":"88e64026-d56b-4dc5-829c-7a7a9f2a1485","sipid":"1049002","username":"6122312312"}
{"info":"Phone calling","time":"1558677782655356","callphone":"812345613","callid":"104906","type":2,"uuid":"5c6f5869-752d-46fd-8ac0-797f83222279","state":1}
{"info":"Phone answer","time":"1558677793055398","callphone":"812345613","callid":"104906","type":2,"uuid":"5c6f5869-752d-46fd-8ac0-797f83222279","state":3}
{"info":"Phone hungup","time":"1558678152815399","callphone":"812345613","callid":"104906","type":2,"uuid":"5c6f5869-752d-46fd-8ac0-797f83222279","state":4}
{"info":"Phone hungup","time":"1558678152815399","uuid":"5c6f5869-752d-46fd-8ac0-797f83222279","state":4,"type":1,"callid":"104906","callphone":"812345613","agentid":"88e64026-d56b-4dc5-829c-7a7a9f2a1485","sipid":"1049002","username":"6122312312"}
 ```
  
 **备注**  
- 无