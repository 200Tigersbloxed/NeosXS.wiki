# NeosXSLib Documentation

## Dependencies

All dependencies that NeosXSLib needs are packed inside of it with ILMerge. You can drop NeosXSLib into [dnSpy](https://github.com/dnSpy/dnSpy) or [dotPeek](https://www.jetbrains.com/decompiler/) and look at it's namespaces for it's dependencies.

## Classes

### NeosXSAPI.cs

NeosXSAPI is the main class to make setting up NeosXS easily. Think of it as a big hub; you can start up the websocket and everything from there. NeosXSAPI is also split with a #define called `NEOS_PLUGIN`.

***

While `NEOS_PLUGIN` is defined, the class type is Component, ICustomInspector.

#### Public Variables

`public readonly Sync<bool> EnableWebsocket`

This enables and disables the websocket state. In the case of multiple components, the Websocket will truly disable only if no other components are reliant on the websocket.

`public readonly Sync<string> Host`

This is the IP Address of where the websocket is being hosted. The default is `ws://localhost`.

`public readonly Sync<int> Port`

This is the Port where the Websocket will run on. The default should be `6875`.

`public readonly Sync<int> XSOPort`

This is the port that XSOverlay's Notifications System runs on. The default should be `42069`. This shouldn't be changed unless you change the XSOverlay port, which you shouldn't unless you really have to.

#### Voids

`BuildInspectorUI(UIBuilder ui)`

Builds the UI for the Inspector? I frankly am unsure what this is, but I saw it in an example, so I stayed with it.

`OnAttach()`

Called whenever the component is attached to a Slot. It will set all the public variables to their default values.

`OnEnabled()`

Called whenever the component is Enabled. It will checked if the Socket is not listening, then if EnableWebsocket is true, then it will Start the socket via. the WebsocketHelper.

`OnChanged()`

Called whenever a change is made to the component. It will update all values in the WebsocketHelper, and start the socket or stop it depending on EnableWebsocket.

`OnDestroy()`

Called whenever the component is destroyed. This will remove one from the WebsocketHelper's ComponentsEnabled and then attempt to stop the socket, if it should be stopped.

***

While `NEOS_PLUGIN` is not defined, the class type is none.

#### Public Variables

`public int XSOPortAPI`

This is the port that XSOverlay's Notifications System runs on. The default should be `42069`. This shouldn't be changed unless you change the XSOverlay port, which you shouldn't unless you really have to.

#### Voids

`StartSocket()`

Will attempt to start the websocket via. the WebsocketHelper

`StopSocket()`

Will stop the websocket via. the WebsocketHelper

`RestartSocket()`

Will attempt to restart the socket via. the WebsocketHelper. It is recommended to use this, rather than StartSocket() and then StopSocket().

`string GetSocketHost()`

Will return the Socket's host in the form of a string.

`int GetSocketPort()`

Will return the Socket's port in the form on an int.

`bool IsSocketListening()`

Will return the status of the Socket in the form of a bool.

`SetSocketHost(string host)`

Will set the host of the Socket to the string provided in the parameter.

`SetSocketPort(int port)`

Will set the port of the Socket to the int provided in the parameter.

`UpdateXSOPort()`

Will update the XSOPort to whatever the XSOPortAPI value is set to. An example call should be

```
NeosXSAPI.XSOPortAPI = 69420;
NeosXSAPI.UpdateXSOPort()
```

This will probably be redone in the future to remove the XSOPortAPI and have UpdateXSOPort have an int parameter.