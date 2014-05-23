第一次网络实验。

至于为什么要用UDP实现停等协议，因为UDP几乎没对网络层提供的服务有什么改动，比较容易在此基础上自定义协议。这个没什么问题吧～

#### 停等协议
所谓停等协议，即发送方每发送一个报文段将等待接收方的确认报文，直到接收到了ACK之后才继续传送下一个，接收到错误的ACK或超时均重传。

#### Node规范
+ [UDP/datagram](http://nodejs.org/api/dgram.html)
+ [standard input](http://nodejs.org/api/process.html#process_process_stdin)

#### 实验内容
既然是模拟，也就是说网络拥塞、报文丢失、正确接收等等都是人为模拟的。

接收方收到数据后，将有三个选择：

+ a. ACK：发送确认收到
+ b. NAK：发送接收报文出错
+ c. timeout：超时

这三个选项用来模拟停等协议在网络中的三种情况。

Note：附加实验是实现rdt3.0描述的GBN协议。

#### GBN协议
是rdt3.0描述的一种流水线协议，即没有等待反馈，可以连续发送分组。接收方提供“累积确认”：反馈序号为n的分组则说明之前的所有分组都正确收到。（详细描述见《自顶向下方法与Internet特色》）

#### Notice！
实现上没难度。不过要说蛋疼之处，就在Node的标准输入方式上。Node处处异步已经阻止不了，就连标准输入也逃不了。在Node中，若想从终端获取输入，必须这么做：
```
process.stdin.on('readable', function () {
  var chunk = process.stdin.read(); // 从标准输入中读取，注意‘不会’阻塞进程
  if (chunk) process.stdout.write(chunk); // 只有输入内容（chunk非空），回显
});
```
这真是一种相当令人蛋碎的写法啊-_-！我们还是来看看怎么回事吧～～

为了防止标准输入的等待阻塞进程，将`process.stdin.read`变为非阻塞，代码立即向后执行，所以说，如果这时紧接着使用`chunk`将会得到`null`。那该怎么做呢？看到外层的那个callback没？没错，在一個事件出发时执行读取动作。`“readable”`事件是不断触发的，所以callback也不断的被加入I/O 观察者的队列中，以此达到获取输入内容。

而数据的发送也是在另一个事件中触发的，这种情况下怎么与数据发送默契协作呢？这就需要为二者之一加锁（lock）了。

拿发送方举例，首次发送数据是在代码中执行的，所以最开始应该等待输入。可以设置一个变量`sent`，如果为`true`说明已发送一个报文段，否则为未发送。
```
sent = false; // 初始化为未发送

...
...
// 在接收数据事件中
switch (msg) {
  case 'a':
    // 收到ACK分组，则允许发送下一个报文段
    sent = false;
    // 恢复标准输入流的读取
    process.stdin.resume();
    break;
  case 'b':
  case 'c':
    console.log('retry sending now...');
    // 重试传输当前的报文段
    sent = true;
    process.stdin.pause();
    dgram_send.send(buf, 0, buf.length, target.PORT, target.ADDRESS);
    timeout_flag = setTimeout(timeout_cb, 1000 * 5);
    break;
}

...
...

function readable_cb() {
  // 如果已发送，则停止从当前的标准输入中读取数据。
  if (sent) return process.stdin.pause();
  input = process.stdin.read();
  if (!input) return;
  buf = new Buffer(input);
  // 发送输入的数据
  dgram_send.send(buf, 0, buf.length, target.PORT, target.ADDRESS);
  // 同时设置sent为已发送
  sent = true;
}
```

代码看着挺别扭，但这么做应该是唯一的办法吧～～不过这次实验的核心要务仅仅是模拟停等协议，不必为这些事分心。

另外一个问题。如果接收方没有“及时的模拟”超时事件或出错事件，发送方将会一直阻塞在那里，一直等待接收方的反馈。这样当然是不行的，如果接收方没有反应，发送方应该判断这是否时由于实际的网络环境导致模拟信息没有传过来。我们可以手动设置一个超时，如果在超时之内没有得到接收者的反馈，自动重传，当重传达到一定次数时，就判断得出当前真实的网络环境过差，提示网络拥塞。
```
ref = 1;  // 初始化一个重传引用计数

...
...

dgram_send.send(buf, 0, buf.length, target.PORT, target.ADDRESS);
// 设定超时时间为5s
timeout_flag = setTimeout(timeout_cb, 1000 * 5);

function timeout_cb() { 
  clearTimeout(timeout_flag);
  // 一旦重传的引用计数超过5次，则给出网络环境判断信息，并重新初始化引用计数器
  if (ref > 5) console.log('network blocking...'), ref = 1;
  // 超时重传
  dgram_send.send(buf, 0, buf.length, target.PORT, target.ADDRESS);
  // 再次设定超时时间
  timeout_flag = setTimeout(arguments.callee, 1000 * 5);
  // 每次重传增加引用计数
  ref++;
}
```

#### 附加实验
本来没打算做这个，但今天闲的蛋疼。。就把这个也给做了，正好拿个额外加分～～

相比上一个停等协议，这个GBN回退N步协议一看就知道需要多个序号的支持。

作为发送方，允许连续发送多个分组，但如何分别跟踪，并限制无限发送呢？首先需要维护一个“窗口”，缓存已经发送但尚未确认的分组。并保存几个变量：`base`、`nextseqnum`、`N`。分别为最早发送但未确认的分组序号、下一个待发送（可以使用）的序号、窗口尺寸。

而接收方仅需要维护一个`expectedseqnum`变量，用来保存期望获取的下一个序号。

最开始base与nextseqnum序号相同，每发送一个新的分组nextseqnum就后跳一位，但`nextseqnum - base`不能超过`N`，这就限制了连续发送分组的数量。而每当接收到正确范围内的ack分组时，base跳到`ack_seq + 1`的位置，使窗口也随之后移`ack_seq - base + 1`位。如果收到不期望的ack或超时信号，则重传窗口中缓存的所有分组。

**计时器的设置**：发送最初分组（并不是仅仅是指第一个分组，而是`base == nextseqnum`）时，启动计时器。每次收到正确范围内的ack时，停止计时器，并检查窗口的缓存分组，如果`base ！= nextseqnum`，说明仍有已发送但未确认的分组在窗口缓存中，这时再次重启计时器。每次超时后也会重启计时器。

**完整代码见repo的子目录`[experiment_1](https://github.com/abbshr/Notes-HIT_computer_network/tree/master/experiment_1)`。**