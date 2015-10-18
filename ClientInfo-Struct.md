This structure is designed to be passed and operated within callbacks. It should be decalred in such callback functions or methods as referece, which the library will populate with the correct data about the current client.

The struct is defined like:

```cpp
struct ClientInfo
{
    int descriptor;
    struct sockaddr_in address;
};
```

The **descriptor** contains the current client socket descriptor and the **address** field contains the corresponding `socketaddr_in` struct for the client.

