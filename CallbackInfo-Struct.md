This struct is designed to unify a registed callback with all the auxiliary properties of the registration. It is defined as follows:

```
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