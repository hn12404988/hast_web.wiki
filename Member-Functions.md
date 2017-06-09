## Member Functions

* **msg_recv** (*const short int* `thread_index`)
  * Thread enter this method to wait for messages. Return `DONE_TEXT` if string message is received, return `DONE_BINARY` is binary message is received, and return `RECYCLE_THREAD` if this thread should be recycled. 
  * Parameter `thread_index` is the index of this thread, which is inherited from `execution` member variable.
  * Return: ( *WebSocketFrameType* )

* **partially_recv** (*const short int* `thread_index`)
  * Thread enter this method to wait for messages, and receive them partially. Return `DONT_TEXT` if message is received and this message is the first one and also the last one.
  * Return `CONTIN_TEXT` if there are more data behind the first one.
  * Return `RECYCLE_THREAD` to notify program to recycle this thread.
  * Parameter `thread_index` is the index of this thread, which is inherited from `execution` member variable.
  * Return: ( *WebSocketFrameType* )

* **more_recv** (*const short int* `thread_index`)
  * Only work with `partially_recv()`.
  * Receive more data of the request.
  * Return `DONE_TEXT`, if this is the last part of the data.
  * Return `CONTIN_TEXT`, if there are more data coming.
  * Return `NO_MESSAGE`, if there is no data coming.
  * Return `ERROR_FRAME`, if something wrong during receiving data.
  * Parameter `thread_index` is the index of this thread, which is inherited from `execution` member variable.
  * Return: ( *WebSocketFrameType* )

* **start_accept** ()
  * Main thread start to receive new connections. 
  * Return: ( *void* )

* **done** (*const short int* `thread_index`)
  * Thread call this method when it is ready to be recycled. 
  * Parameter `thread_index` is the index of this thread, which is inherited from `execution` member variable.
  * Return: ( *void* )

## Member Functions (ws_server)

* **init** (*std::string* `port`, *short int unsigned* `max` = 0)
  * Server build a Websocket port at `port` to receive connection. `max` stand for maximum amount of thread can this server use. Default is unlimit.
  * Return: ( *bool* )

* **echo_back_msg** (*const short int* `thread_index`, *const char** `msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `thread_index` is index of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )

* **echo_back_msg** (*const short int* `thread_index`, *std::string* &`msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `thread_index` is index of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )

## Member Functions (wss_server)

* **init** (*std::string* `crt`, *std::string* `key`, *std::string* `port`, *short int unsigned* `max` = 0)
  * Server build a Websocket Secure port at `port` to receive connection. `max` stand for maximum amount of thread can this server use. Default is unlimit.
  * Parameter `crt` is the absolute path of your certification file.
  * Parameter `key` is the absolute path of your key file.
  * Return: ( *bool* )

* **echo_back_msg** (*const short int* `thread_index`, *const char** `msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `thread_index` is index of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )

* **echo_back_msg** (*const short int* `thread_index`, *std::string* &`msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `thread_index` is index of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )

* **echo_back_msg** (*SSL\** `ssl`, *const char** `msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `ssl` is pointer of SSL object of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )

* **echo_back_msg** (*SSL\** `ssl`, *std::string* &`msg`)
  * Send message (`msg`) as reply to client.
  * Parameter `sll` is pointer of SSL object of this thread.
  * Parameter `msg` is the message you want to send back to client.
  * Return: ( *void* )