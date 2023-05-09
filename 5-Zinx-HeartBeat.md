## 1. HeartBeat Mechanism
Zinx provides a heart beat mechanism, which is bi-directional. Both the server and the client can send heart beat messages to each other. The overall process of Zinx's heart beat mechanism is as follows:
![](https://cdn.nlark.com/yuque/0/2023/jpeg/26269664/1679991105452-d6c02009-e3c6-40c2-b8ad-b5d2f2c58b1f.jpeg)
The process of heartbeat detection as part of the above mechanism is as follows:
![](https://cdn.nlark.com/yuque/0/2023/jpeg/26269664/1679972239881-80d92e72-0a22-469f-814f-3607980c82c7.jpeg)

The parameters involved in the heartbeat detection process, such as `interval`, `HeartBeatMax`, `MakeMsg` (to make heartbeat messages), `OnRemoteNotAlive` (the callback logic for remote heartbeat timeout), `HeartBeatMsgID` (the message ID for heartbeat messages), and `Router` (the logic to handle heartbeat messages), can all be configured by developers. If developers have no customized requirements, Zinx also provides some default parameters for developers to use directly.

## 2 Default parameter to start HeartBeat detection
### 2.1 Default parameters

| **Parameter**                                            | **Default Value**                    |
| --------------------------------------------------- | ----------------------------------------- |
| **HeartBeatMsgID**                                  |          99999(integer)                   |
| **interval**        (detection interval / heartbeat message sending interval) |  passed to StartHeartBeat method as 3 seconds |
| **HeartBeatMax**  (maximum heartbeat timeout)       |        10s                                |
| **OnRemoteNotAlive**  (callback logic for remote heartbeat timeout) |    Default heartbeat detection function    |
| func notAliveDefaultFunc(conn ziface.IConnection)  |                                           |
| **HeartBeatMax** |  10 seconds |
|||