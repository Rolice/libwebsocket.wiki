This struct is designed to unify a registed callback with all the auxiliary properties of the registration. It is defined as follows:

```cpp
struct CallbackInfo
{
	CallbackType type;
	CallbackHandle handle;
	void *callback;

	CallbackInfo()
	{
	}

	CallbackInfo(CallbackType type, CallbackHandle handle, void (*callback)())
	{
		type = type;
		handle = handle;
		callback = callback;
	}
};
```

The **type** field comes from enum definition and serve to designate what is the kind of the callback (when to trigger):

```cpp
enum CallbackType
{
	CT_CONNECTED,
	CT_DISCONNECTED,
	CT_FRAME,
	CT_MESSAGE
};
```
The **handle** is of type `CallbackHandle` and it is randomly generated one. When registering a callback with `RegisterCallback` you will receive such handle from that method. It is declared as:

```cpp
typedef unsigned int CallbackHandle;
```

The last field **callback** is a pointer to any function as different callbacks are with dirrent signature. It will be later casted to poper callback function signature with the aid of the **type** field. Then it will be invoked on the proper event.

**Note:** This struct is designed for internal libwebsocket usage. You are not required to invoke it anywhere in your code to utilize the libwebsocket functionality.