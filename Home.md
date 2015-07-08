# iComet APIs

## iComet 在系统中的角色

![](http://www.ideawu.com/icomet/icomet-role.png)

## 公共端口

客户端(浏览器, 手机app等)连接到公共端口, 接收服务器的推送. 默认的公共端口是 ```8100```.

### 订阅频道

__请求:__

__Long-polling__

	http://127.0.0.1:8100/poll?cname=$channel&seq=$next_seq&token=$token

__Forever iframe__

	http://127.0.0.1:8100/iframe?cname=$channel&seq=$next_seq&token=$token

__Streaming(HTTP endless chunk)__

	http://127.0.0.1:8100/stream?cname=$channel&seq=$next_seq&token=$token

__Parameters:__

* cname: 频道的名字.
* token: 由 ```/sign``` 接口返回的 token, 是访问 token 的安全令牌.
* seq: 客户端想接收的下一条消息的序号, 从```1```开始.

__响应:__

如果HTTP响应的状态码不是 ```200```, 一般是 iComet server 挂了.

__Long-polling__

	icomet_cb([{type: "data", cname: "a", seq: "1", content: "a"}]);
	icomet_cb({type: "data", cname: "a", seq: "1", content: "a"});

长连接模式每收到一条消息, HTTP请求就完成了. 当有老的消息时, 返回的是前一种, 多条(或者仅一条)老消息被放在一个数组里. 如果是新消息, 返回的是后一种.

__Forever iframe__

	<script>parent.icomet_cb({type: "data", cname: "a", seq: "0", content: "a"});</script>

每一条消息作为一个 HTTP chunk 返回.

__Streaming(HTTP endless chunk)__

	{type: "data", cname: "a", seq: "1", content: "a"}

这种模式一般用于非网页模式的客户端, 如手机 app. 每一条消息作为一个 HTTP chunk, 只有消息本身的 json 文本, 不包含额外的广西.

__Parameters:__

* type: 消息类型
	* data: 正常的消息.
	* __next_seq: 当客户端收到这种类型的消息, 必须重置其序列号.__
	* noop: 心跳消息.
	* 429: Error message, too many channels/subscribers.
	* 401: Error message, token error.

## 管理端口

管理端口是内部端口, 被内部的系统调用. 例如, 创建频道, 推送消息, 关闭频道, 等等. 默认的配置禁止客户端访问管理端口. 默认的管理端口是 ```8000```l

### `/sign` 创建频道

__请求:__

	http://127.0.0.1:8000/sign?cname=$channel[&expires=60]

The created channel will be waiting for 60 seconds to expire before any subscriber arrives.

__响应:__

	{type: "sign", cname: "a", seq: 0, token: "36289dcb55bc35aa6893f7557b7fc28c", expires: 30, sub_timeout: 10}

### `/push` Push message

__请求:__

	http://127.0.0.1:8000/push?cname=$channel&content=$content

__响应:__

	{type: "ok"}

```/push``` is an replacement of ```/pub```, by using ```/push```, the icomet server will escape any special char._ Just pass any string to the server by ```/push```, icomet server will do the rest.

### ~~(Deprecated)`/pub` Publish/Push message~~

__请求:__

	http://127.0.0.1:8000/pub?cname=$channel&content=$content

__响应:__

	{type: "ok"}

```content``` 必须是 json 编码的文本, 但不包括前面和后面的引号.

### `/close`

__请求:__

	http://127.0.0.1:8000/close?cname=$channel

__响应:__


### `/info`

获取 comet-server 或者某个频道的信息.

__请求:__

	http://127.0.0.1:8000/info

* cname: 频道的名字(可选)

__响应:__

如果不指定 cname:

	{"version": "0.2.2.1", "channels": 0, "subscribers": 0}

如果指定 cname:

	{"cname": "a", "subscribers": 0}

### `/check`

检查某个频道是否存在, 且有订阅者连接.

__请求:__

	http://127.0.0.1:8000/check?cname=$channel

__响应:__

	{"a": 1}
	{}

### `/psub`

Subscriber to comet-server's channel creation and deletion events, events are received as HTTP chunks.

__请求:__

	http://127.0.0.1:8000/psub

__响应:__

	1 channel
	0 channel

