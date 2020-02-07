Here is a list of WebSocketCommander used by FroxyNetwork:

Unregistered messages: These messages will not be registered because they are used by the program
* **auth**:
    * Used by: ServerManager
    * Sent by: Servers
    * Description: Register through WebSocket
    * Params: <id | bungeecord>
* **connection**:
    * Used by: Servers
    * Sent by: ServerManager
    * Description: Indicate server is connected and authenticated
* **register**: Used by ServerManager and sent by Servers to indicate Server want to register specific channel
* **unregister**: Used by ServerManager and sent by Servers to indicate Server want to unregister specific channel


* **stop**: Used by FroxyNetwork and sent by ServerManager to close server with or without reason

* **WebSocketRegister**: Used by FroxyBungee and sent by ServerManager when a new Server is registered, opened and loaded
* **WebSocketUnregister**: Used by FroxyBungee and sent by ServerManager when a Server is closing