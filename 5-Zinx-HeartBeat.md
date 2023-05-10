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
| **OnRemoteNotAlive**  (callback logic for remote heartbeat timeout) |  <img width="714" alt="image" src="https://user-images.githubusercontent.com/7778936/237062330-3753d048-434a-499b-ba4b-3f4d90810937.png">  |
| func notAliveDefaultFunc(conn ziface.IConnection)  | <img width="699" alt="image" src="https://user-images.githubusercontent.com/7778936/237062719-bc5926e3-2f10-43aa-8db4-9bbfc8ecd061.png">
|

## 2.2 Start Heartbeat Detection with Default Parameters on Server Side
```go
package main

import (
	"github.com/aceld/zinx/znet"
	"time"
)

func main() {
	// Create a new server instance
	s := znet.NewServer()

	// Start heartbeat detection with default parameters (check every 3 seconds)
	s.StartHeartBeat(3 * time.Second)

	// Start the server
	s.Serve()
}

```
## 2.3 Starting default Heartbeat detection for client
```go
package main

import (
	"github.com/aceld/zinx/znet"
	"time"
)

func main() {
	// Creating a client instance
	client := znet.NewClient("127.0.0.1", 8999)

	// Starting Heartbeat detection, checking every 3 seconds by default
	client.StartHeartBeat(3 * time.Second)

	// Starting the client
	client.Start()

	// Waiting for an interrupt signal to prevent the process from exiting
	select {}
}
```



