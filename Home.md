# iComet APIs

## Public port

The public(or front) port is the port that clients can connect to and receive messages from the comet server. The default port number is ```8100```.

### Subscribe to a channel

__Request:__

__Long-polling__

	http://127.0.0.1:8100/poll?cname=$channel&seq=$next_seq&token=$token

__Forever iframe__

	http://127.0.0.1:8100/iframe?cname=$channel&seq=$next_seq&token=$token

__Streaming(HTTP endless chunk)__

	http://127.0.0.1:8100/stream?cname=$channel&seq=$next_seq&token=$token

__Parameters:__

* cname: The name of the channel this client will subscribe to.
* token: Token is returned by ```/sign```.
* seq: The sequence number of the next data message that will be sent by iComet server, the first seq is `1`. iComet client must remember every message's sequence number, plus it with 1, and used for next polling or reconnect streaming.

__Response:__

If the HTTP response tatus code is not ```200```, it is likely that the iComet server is down.

__Long-polling__

	icomet_cb([{type: "data", cname: "a", seq: "1", content: "a"}]);
	icomet_cb({type: "data", cname: "a", seq: "1", content: "a"});

When there are buffered messages attached with the channel, the response is as the first one, the parameter of the function call is an array of message objects.

When a new message arrives, the response is as the second one, the parameter of the function call is the message object.

Since the response is received, the request is finished, so the client must send another request.

__Forever iframe__

	<script>parent.icomet_cb({type: "data", cname: "a", seq: "0", content: "a"});</script>

Each message(__old and new__) is responsed as a HTTP chunk, the chunk is a snipet of JavaScript code, the request is not finished, so client do not need to send another request.

__Streaming(HTTP endless chunk)__

	{type: "data", cname: "a", seq: "1", content: "a"}

Each message(__old and new__) is responsed as a HTTP chunk, the request is not finished, so client do not need to send another request.

__Parameters:__

* type: The type of this message
	* data: A normal message.
	* __next_seq: The client should reset its seq to the specified seq.__
	* noop: A heartbeat message.
	* 429: Error message, too many channels/subscribers.
	* 401: Error message, token error.

## Administration port

The administration(or admin) port is the port that internal services will connect to, to create a channel, publish a message, close a channel, etc. Clients are forbidden to connect to this port. The default port number is ```8000```.

### `/sign` Create channel

__Request:__

	http://127.0.0.1:8000/sign?cname=$channel[&expires=60]

The created channel will be waiting for 60 seconds to expire before any subscriber arrives.

__Response:__

	{type: "sign", cname: "a", seq: 0, token: "36289dcb55bc35aa6893f7557b7fc28c", expires: 30, sub_timeout: 10}

### `/push` Push message

__Request:__

	http://127.0.0.1:8000/push?cname=$channel&content=$content

__Response:__

	{type: "ok"}

```/push``` is an replacement of ```/pub```, by using ```/push```, the icomet server will escape any special char._ Just pass any string to the server by ```/push```, icomet server will do the rest.

### ~~(Deprecated)`/pub` Publish/Push message~~

__Request:__

	http://127.0.0.1:8000/pub?cname=$channel&content=$content

__Response:__

	{type: "ok"}

```content``` must be json encoded string without leading quote and trailing quote.

### `/close`

__Request:__

	http://127.0.0.1:8000/close?cname=$channel

__Response:__


### `/info`

Get information about the comet-server.

__Request:__

	http://127.0.0.1:8000/info

* cname: The name of the channel

__Response:__

If cname is not presented:

	{"version": "0.2.2.1", "channels": 0, "subscribers": 0}

If cname is presented:

	{"cname": "a", "subscribers": 0}

### `/check`

Check if a channel is available(created and/or subscriber connected).

__Request:__

	http://127.0.0.1:8000/check?cname=$channel

__Response:__

	{"a": 1}
	{}

### `/psub`

Subscriber to comet-server's channel creation and deletion events, events are received as HTTP chunks.

__Request:__

	http://127.0.0.1:8000/psub

__Response:__

	1 channel
	0 channel

