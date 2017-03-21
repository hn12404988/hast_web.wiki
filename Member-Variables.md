## Public Member Variables

* *std::function\<void(const short int)\>* **execute**
  * This function is where a new request start to work. Usually, you set this members to your lambda function.
  * If this member is not assigned, the server will not start accept connections.
  * *const short int* is the index of thread.

* *std::function\<void(const int)\>* **on_close**
  * This function is where a connection be closed. Usually, you set this members to a normal function (lambda function is no problem as well).
  * This member can be left to be unassigned. The server just won't do anything when it lose connections.
  * *const int* is file descriptor of a closing connection.

* *std::vector\<std::string\>* **raw_msg**
  * The raw message of the request that this thread is processing with.

## Public Member Variables (ws_server)

* *std::function\<void(const int)\>* **on_open**
  * This function is where a new connection come in. Usually, you set this members to a normal function (lambda function is no problem as well).
  * This member can be left to be unassigned. The server just won't do anything when it receive new connections.
  * *const int* is file descriptor of a new connection.

* *std::vector\<int\>* **socketfd**
  * The file descriptor of socket that this thread is processing with.

## Public Member Variables (wss_server)

* *std::function\<void(SSL \*ssl)\>* **on_open**
  * This function is where a new connection come in. Usually, you set this members to a normal function (lambda function is no problem as well).
  * This member can be left to be unassigned. The server just won't do anything when it receive new connections.
  * *SSL \*ssl* is pointer of a SSL object that just connected.

* *std::vector\<SSL\*\>* **socketfd**
  * The pointer of SSL object that this thread is processing with.
