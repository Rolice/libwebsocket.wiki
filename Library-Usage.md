## Preface
To use the library in your projects you have to build them against it with the `-lwebsocket` flag.

All contents of the library are separated in a namespace called `ws`. You can simply import it like:

```cpp
using namespace ws;
```

There are two headers which allow the utilization of the functionlity inside, you can include them like:
```cpp
#include "WebSocket.hpp"
#include "Callback.hpp" // Optional to include, its included in WebSocket.hpp above
```
You will have to specify the path to their location, or to pass an argument while building and linking like: `-I/path/to/the/libwebsocket`.

These headers contains declarations of main classes and callback functions which provide the functionality for implementing WebSocket server application.

The main class is the `WebSocket`. It accepts new connections, make handshakes and provide mechanism for communication through the so called frames (WebSocket Frames). Their definition is in `Frame.hpp` header, they can also be used by the consumer applications. This header is also included inside `WebSocket.hpp` and this makes including it as is optional.

## Dependencies
The library is build with -ldl flag inside the builder script only to handle dynamic loading in future. It uses the `std::string`, `std::map`, `std::multimap`, `std::vector` and some other types of the Standard Library.

## Utilizing WebSockets
The class mentioned above `WebSocket` has to be instantiated into object, which will listen for new connections, accept them and serve them. This is simply done like:

```cpp
ws::WebSocket *websock = new WebSocket();
```

With the object ready to use you can register any callback functions to be triggered by the library on certain events, like *new connection*, *client disconnected*, *frame received* or *message received*. The last two are mostly identical, as in most cases one message with be received with one frame, because the single frame size limit is **2<sup>64</sup> bytes** - **~18.4467441 exabytes**. This is fair enough as one exabyte is **~1 000 000 terabytes** and **1 terabyte is equal to ~1000 gigabytes**. The WebSocket protocol is designed as streaming one and the possibility to send more that one frame is to bypass any possible limits.

So now back to the callbacks. There are signatures of such callback functions or methods declared inside `Callback.hpp` like:

```cpp
typedef void (*ConnectedCallback)(struct ClientInfo &info, char *handshake_key);
typedef void (*DisconnectedCallback)(struct ClientInfo &info);
typedef void (*FrameCallback)(struct ClientInfo &info, ws::Frame *frame);
typedef void (*MessageCallback)(struct ClientInfo &info, char *message, size_t length);
```
### ConnectedCallback
If you are going to receive new connections events you have to define your own function or method which will be triggered on every new connection. This funciton should follow the signature of `ConnectedCallback`, i.e. it should return `void` and it has to accept two arguments. The first is ClientInfo (defined in `Callback.hpp`) and the second is for the generated server handshake key. They are both references as the library will fullfil these params with the actual data. Example:

```cpp
void onNewConnection(struct ws::ClientInfo &info, char *handshake_key)
{
    // Do what you want to do on new connection (log user, refresh lists, etc.)
}
```

You can register the function above as callback to inform the library that it will have to call it every time when new connection appear like:

```cpp
ws::CallbackManager::RegisterCallback(static_cast<ws::ConnectedCallback>(&onNewConnection));
```

### DisconnectedCallback
Such callbacks will be triggered every time a client is disconnected. An example function is:

```cpp
void onDisconnected(struct ws::ClientInfo &info)
{
    // Do what you want to do when client disconnects (refresh lists, cleanup resources etc.)
}
```

The registration of such function as callback for the library goes as:

```cpp
ws::CallbackManager::RegisterCallback(static_cast<ws::DisconnectedCallback>(&onDisconnected));
```

### FrameCallback and MessageCallback
Callbacks like these will be trigger on receiving new WebSocket frame or complete message. They are expected to overlap in most cases as mentioned above. Exaple functions are:

```cpp
void onFrame(struct ws::ClientInfo &info, ws::Frame *frame)
{
    // Do operations on the frame, etc.
}

void onMessage(struct ws::ClientInfo &info, char *message, size_t length)
{
    // Handle new message, i.e. server command, send chat message to the chat room, etc.
}
```

To register these functions as callbacks you can call `RegisterCallback` like:

```cpp
ws::CallbackManager::RegisterCallback(static_cast<ws::FrameCallback>(&onFrame));
ws::CallbackManager::RegisterCallback(static_cast<ws::MessageCallback>(&onMessage));
```

This concludes the implentation and registration of callback functionality within the server application. Using them you can implement your business logic. Note that some arguments are not passed by reference but they are pointers. These pointers will be pointing to content in memory. Such difference appear because of a usage of variadic function calls inside the `CallbackManager`, i.e. the `Trigger` method.

## Accepting Connections
After instantiating an object and registering of callbacks we are ready to listen and accept incomming connections. Each connection is assumed to be one client. This can simply be done by calling the `Listen` method of your `WebSocket` object.

```cpp
websock->Listen();
```

This is all you have to do. From now on the library is waiting for new connections and on certain events it will trigger (call) your callback functions with the proper data populated.

**Note:** An option to stop listening is to call the `Stop` method on your `WebSocket` object, like:

```cpp
websock->Stop();
```