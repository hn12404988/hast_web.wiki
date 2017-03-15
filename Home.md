## Introduction
hast_web only has a server class, `ws_server`. It open an websocket port to receive messages from browsers or other clients.

## Public Members

* *std::function\<void(const short int)\>* **execute**
  * This function is where a new request start to work. Usually, you set this members to your lambda function.
  * If this member is not assigned, the server will not start accept connections.

* *std::function\<void(const int)\>* **on_open**
  * This function is where a new connection come in. Usually, you set this members to a normal function (lambda function is no problem as well).
  * This member can be left to be unassigned. The server just won't do anything when it receive new connections.

* *std::function\<void(const int)\>* **on_close**
  * This function is where a connection be closed. Usually, you set this members to a normal function (lambda function is no problem as well).
  * This member can be left to be unassigned. The server just won't do anything when it lose connections.

* *std::vector\<int\>* **socketfd**
  * The file descriptor of socket that this thread is processing with.

* *std::vector\<std::string\>* **raw_msg**
  * The raw message of the request that this thread is processing with.


## Methods

* **msg_recv** (*const short int* `thread_index`)
  * Thread enter this method to wait for messages. Return `true` if message is received, return `false` if this thread should be recycled. 
  * Return: ( *bool* )

* **start_accept** ()
  * Main thread start to receive new connections. 
  * Return: ( *void* )

* **init** (*std::string* `port`, *short int unsigned* `max` = 0)
  * Server build a Websocket port at `port` to receive connection. `max` stand for maximum amount of thread can this server use. Default is unlimit.
  * Return: ( *bool* )

* **done** (*const short int* `thread_index`)
  * Thread call this method when it are ready to be recycled. 
  * Return: ( *void* )

* **echo_back_msg** (*const int* `socket_index`, *const char** `msg`)
  * Send message (`msg`) as reply to client.  
  * Return: ( *void* )

* **echo_back_msg** (*const int* `socket_index`, *std::string* &`msg`)
  * Send message (`msg`) as reply to client.  
  * Return: ( *void* )
