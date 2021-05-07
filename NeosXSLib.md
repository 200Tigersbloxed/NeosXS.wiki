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

***

### WebsocketHelper.cs

WebsocketHelper is made to control the Websocket easily all within one class. This usually shouldn't be called directly, but you can if you need to.

Note that all voids and variables and the class itself are/is a static class. You cannot initiate this class with a new identifier.

#### Public Variables

`WebsocketServer wssv`

The WebsocketServer. This derives from websocket-sharp.

`bool IsSocketServerListenting`

A boolean that is set manually after starting or stopping the websocket. May be better to use wssv to check if the WebsocketServer is listening if you need it to be correct.

`string host`

The IP Address the websocket runs on.

`int port`

The port the websocket runs on.

`int XSOPort`

The port that XSOverlay runs on. SHouldn't be changed unless you really cannot have it running on 42069.

`int ComponentsEnabled`

Only used when the plugin version of NeosXS is used.

#### Voids

`WebSocketServer StartSocket()`

Attempts to start the websocket. Using the return is optional, but you can also use wssv.

`StopSocket()`

Will stop the socket. Will not stop the socket if ComponentsEnabled is greater than 0.

`WebSocketServer RestartSocket()`

Will restart the socket. Recommended to use this rather than StopSocket() and then StartSocket(). Using the return is optional, but you can also use wssv.

***

### NeosXSWSB : WebSocketBehavior

The behavior class to handle Websocket Events such as messages. Inside of WebsocketHelper.cs

The messages received will be split into 3 strings. The messageType is parsed from the first string with the messageType Enum, the username is usually the second split, and any extras are the third string split. There is a Custom message type, which can be sent with the identifier `custom`.

***

### XSHelper.cs

The class meant to send notifications to XSOverlay easily.

#### Public Variables

There are no public variables.

#### Voids

`SendNotification(int Port, string title, string content, int messageType = 0, int index = 0, float timeout = 0.5f, float height = 175, float opacity = 1, float volume = 0.7f, string audioPath = "", bool useBae64Icon = false, string icon = "", string sourceApp = "")`

Only Port, title, and content are required, the others are optional. For info on what the variables are, see the [XSOverlay Notifications API Documentation](https://xiexe.github.io/XSOverlayDocumentation/#/NotificationsAPI).

***

### NotificationSender.cs

Just passes through SendNotification, but with presets for certain messageTypes.

#### Public Variables

There are no public variables.

#### Voids

`OnUserJoined(string username, string platform, int XSOPort)`

Sends the preset OnUserJoined to the XSHelper.

`OnUserLeft(string username, int XSOPort)`

Sends the preset OnUserLeft to the XSHelper.

`UserPresentInWorldChanged(string username, bool value, int XSOPort)`

Sends the preset UserPresentInWorldChanged to the XSHelper.

`UserPresentInHeadsetChanged(string username, bool value, int XSOPort)`

Sends the preset UserPresentInHeadsetChanged to the XSHelper.

***

### LogHelper.cs

Meant to make logging easy for both the Plugin and Non-Plugin. Should be avoided if you can't use either `Console.Log()` or `UniLog.Log`.

***

While `NEOS_PLUGIN` is defined,

#### Public Variables

There are no public variables

#### Voids

`Debug()`

Sends a Debug via. UniLog

`Warn()`

Sends a warning via. UniLog

`Error()`

Sends an error via. Unilog

***

While `NEOS_PLUGIN` is not defined,

#### Public Variables

There are no public variables.

#### Voids

`Debug()`

Sends a Debug via. Console.Log()

`Warn()`

Sends a warning via. Console.Log()

`Error()`

Sends an error via. Console.Log()

***

*GlobalSupressions.cs is not a part of NeosXS*

*NeosXS_Headless is an example of NeosXSLib, NOT a separate library*