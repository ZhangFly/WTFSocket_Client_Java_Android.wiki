wtf.socket

# WTFSocketSession

与某个目标的会话对象，本身保存了与目标对象会话的上下文环境。

需要注意的是 sendMsg() 与 replyMsg() 方法的区别是：

- sendMsg():

    会产生新的msgId

- replyMsg()

    会使用原来消息的msgId

为了防止回调地狱，replyMsg() 暂时不能设置 handler/timeout，因为目前没有找到很好的解决方案。

所有消息的发送均是异步的，消息会先保存在 session 的等待发送队列中，在每个发送周期到达时发送。所有即时框架未就绪，依然可以使用发送消息，所有的消息将会在框架就绪后被统一发送。

## Fields Summary

None

## Constructor Summary

None

## Methods Summary

| Modifler and Type | Method | Description |

| - | - | - |

| String | getFrom() | 获取自身名字 |

| String | getTo() | 获取会话对象名字 |

| void | sendMsg(WTFSocketMsg msg) | 发送消息 |

| void | sendMsg(WTFSocketMsg msg, WTFSocketHandler handler) | 发送消息并处理 |

| void | sendMsg(WTFSocketMsg msg, WTFSocketHandler handler, int timeout) | 发送消息并处理，并设置等待延时 |

| void | cancelMsg(WTFSocketMsg msg) | 取消发送消息 |

| void | replyMsg(WTFSocketMsg reply, WTFSocketMsg original) | 回复某条消息 |

| void | setDefaultResponse(WTFSocketHandler defaultResponse) | 设置默认的消息响应 |

| void | removeDefaultResponse() | 移除默认的消息响应 |

| void | close() | 关闭会话 |

