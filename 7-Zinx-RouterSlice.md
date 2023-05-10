## 1. RouterHandler

In Zinx, the original routing abstraction has been converted into a function type:

```go
// A routing function that includes the request body Requset
type RouterHandler func(request IRequest)
```
This function is identical to the routing function that needed to be implemented in the original code, `Handle()`, except that it does not require the construction of an empty structure. Currently, to use the new version of the routing, the `RouterSlicesMode` configuration must be set to `True`.

## 2. IRouterSlices

The RouterSlices mode of Zinx introduces significant differences from the previous version, as it supports adding one or more functions to a route at a time, and it simplifies route management while providing greater flexibility for business operations.The Zinx RouterSlices mode has two parts in its route interface definition, the route itself and the route group manager.

Route manager itself: First and foremost, it should be noted that the methods of IRouterSlices are not directly exposed, but are wrapped into methods of the Server and can be obtained through the router itself. There are three primary methods of the route itself, as follows:

```go
type IRouterSlices interface {
    // Add global components
    Use(Handlers ...RouterHandler)

    // Add a route
    AddHandler(msgId uint32, handlers ...RouterHandler)

    // Router group management, and return a group router manager
    Group(start, end uint32, Handlers ...RouterHandler) IGroupRouterSlices

    // Get the method set collection for processing
    GetHandlers(MsgId uint32) ([]RouterHandler, bool)
}
```

### Use

The essence of the Use() method is to add one or more specified functions to all current routes. Use() can be used multiple times for more flexible middleware configuration. For example, if we need to perform authentication on all routes, we can use Use() to add this middleware to all routes. In the following example, route 1 will first execute Auth1 and then execute TestFunc:
```go
func Auth1(request ziface.IRequest) {
	// Verify business, default to pass.
	fmt.Println("I am the Auth1, I will always pass.")
}

// I am a business function.
func TestFunc(request ziface.IRequest) {
	fmt.Println("I am a business function.")
}

func main() {
    server.Use(Auth1)
    server.AddRouterSlices(1, TestFunc)
    server.Serve()
}
```

There may be some special cases where some routes do not need or do not want to check permissions. In this case, we need to adjust the location of Use(). In the following code, use is in the middle of routes 1 and 2, so only the routes below 2 will be affected. That is to say, Use() will only affect all routes after it is executed. Route 1 before Use() will not be affected and only TestFunc will be executed. Similarly, put all routes that do not need authentication at the top:

```go
func Auth1(request ziface.IRequest) {
	// Verify business, default to pass.
	fmt.Println("I am the Auth1, I will always pass.")
}

// I am a business function.
func TestFunc(request ziface.IRequest) {
	fmt.Println("I am a business function.")
}

func main() {
    // Not affected by Use()
    server.AddRouterSlices(1, TestFunc)
    
    server.Use(Auth1)
    // Affected by Use()
    server.AddRouterSlices(2, TestFunc)
   
    //... Other routes
  
    server.Serve()
}
```

If you use Protobuf3 as the format protocol for front-end and back-end communication, you may have a more classic requirement, that is, to deserialize protobuf3 messages. If each route needs to be parsed, it is better to write it as a public component as follows:

```go
func Auth1(request ziface.IRequest) {
	// Verify business, default to pass.
	fmt.Println("I am the Auth1, I will always pass.")
}

func ProtoUnmarshal(request ziface.IRequest) {

    // Decode your data
    data:=decode(request.Data)
    // Protobuf deserialization
    pb := &SocketGameProtocol.MainPack{}
    proto.Unmarshal(data, pb)
    // Bind to Response for subsequent operations
    request.SetResponse(data)
}


// I am a business function.
func TestFunc(request ziface.IRequest) {
	fmt.Println("I am a business function.")
}

func main() {
    server.Use(Auth1,ProtoUnmarshal)
    server.AddRouterSlices(1, TestFunc)
    server.Serve()
}
```
As mentioned earlier, Use can add multiple components. Route 1 will still execute Auth1 first, then ProtoUnmarshal, and finally TestFunc.