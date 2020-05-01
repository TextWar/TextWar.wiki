# Event

TextWar provides a complete event system that can be accurate and use events before and after actions.

## Listener interface

The `Listener` interface is a necessary interface for all listeners. When you define a listener, you need to implement it. It will be explained in the plugin section

## Listener priority

The `EventPriority` enumeration class provides priority definitions, they will be applied to the EventManager annotation, this will be mentioned in the plug-in part

## EventManager

EventManager is used to indicate a method that will be called by the event, which is marked with type, priority, type represents before and after the call, if type is `0`, it is called before the action is completed, type `1` is called after the action

## Events

- PlayerEvent
   - PlayerJoinEvent
   - PlayerExitEvent
   - PlayerActionEvent
     - PlayerMoveEvent
   - MessageEvent
     - PlayerChatEvent
     - BroadcastEvent
     - PlayerMessageEvent
- MapEvent
   - MapLoadEvent
- ProtocolEvent
   - PacketReceiveEvent
   - PacketSendEvent
- CommandEvent
   - CommandExecuteEvent
   - FoundCommandEvent
- ServerCloseEvent
- ServerReloadEvent

