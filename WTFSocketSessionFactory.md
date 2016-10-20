wtf.socket

# Class WTFSocketSessionFactory

public class **WTFSocketSessionFactory** extends Object

创建 WTFSocketSession 会话的工厂，会话工厂管理所有 WTFSocketSession。框架启动前需要首先将其初始化。

**Need:**

JDK 1.7 or later

- - -

## Fields Summary

| Modifler and Type | Field | Description |
| - | - | - |
| static WTFSocketSession | [SERVER](#SERVER) | 与服务器的会话 |

## Constructor Summary

None

## Methods Summary

| Modifler and Type | Method | Description |
| - | - | - |
| static void | [init\(WTFSocketConfig config\)](#init) | 初始化 |
| static void | [deInit\(\)](#deInit) | 反初始化 |
| static void | [reInit\(\)](#reInit) | 重新初始化 |
| static WTFSocketSession | [getSession\(String to\)](#getSession) | 获取与目标对象的会话，如果会话已经存在则返回该会话，否则建立新的会话 |
| static void | [closeSession\(WTFSocketSession session\)](#closeSession) | 关闭与目标对象的会话 |
| static void | [setDefaultResponse\(WTFSocketHandler defaultResponse\)](#defaultResponse) | 设置默认的消息响应 |
| static void | [removeDefaultResponse\(\)](#removeDefaultResponse) | 移除默认的消息响应 |
| static void | [addEventListener\(WTFSocketEventListener listener\)](#addEventListener) | 添加事件监听者 |
| static void | [removeEventListener\(WTFSocketEventListener listener\)](#removeEventListener) | 移除事件监听者 |
| static boolean | [isAvailable\(\)](#isAvailable) | 查询框架是否就绪 |

- - -

## Details

<h4 id="SERVER">SERVER</h4>

public static SERVER: WTFSocketSession

框架启动时会自动创建一个到服务器的会话。与服务器的会话具有最高优先级，既当该会话中有等待发送的消息时，会优先被发送。

- - -

<h4 id="init">init()</h4>

public static void **init**(WTFSocketConfig config)

初始化框架。框架只有在初始化成功后才能正常收发数据。

但是者并不意味着必须要等待框架启动成功才能使用，由于框架的启动是异步的，如果在框架未初始化成功时提交了数据，将会被保存在等待队列中，当框架启动成功时被统一发送。但是此时无法接收数据。

##### params

config - 框架配置参数

##### return

void

- - -

<h4 id="deInit">deInit()</h4>

public static void **deInit**()

反初始化框架。框架反初始化会关闭socket连接，但是并不会关闭已打开的会话，你仍然可以使用这些会话，提交的数据将会被保存在等待队列中，当框架再次启动时被统一发送。但是此时无法接收数据

##### params

void

##### return

void

- - -

<h4 id="reInit">reInit()</h4>

public static void **reInit**()

重现初始化框架。会使用上次提交的配置。

##### params

void

##### return

void

- - -

<h4 id="getSession">getSession()</h4>

public static WTFSocketSession **getSession**(String to)

获取到指定对象的会话，如果会话不存在则创建，如果会话已存在会返回该会话。

##### params

to - 会话对象的标志

##### return

WTFSocketSession 会话对象

- - -

<h4 id="closeSession">closeSession()</h4>

public static void **closeSession**(WTFSocketSession session)

关闭会话对象，会释放会话里面保存的消息。

##### params

session - 需要关键的会话对象

##### return

void

- - -

<h4 id="setDefaultResponse">setDefaultResponse()</h4>

public static void **setDefaultResponse**(WTFSocketHandler defaultResponse)

设置 WTFSocketSessionFactory 的默认响应对象。

```java

WTFSocketSessionFactory.setDefaultResponse(new WTFSocketHandler() {

    @Override
    public boolean onReceive(WTFSocketSession session, WTFSocketMsg msg) {
        System.out.println(String.format(
            "receive msg from <%s> to <%s>:\nmsg => %s"), 
            session.getTo(), 
            session.getFrom(), 
            msg
        ));
        return true; // 如果不想中断消息派发，则返回false
    }

    @Override
    public boolean onException(WTFSocketSession session, WTFSocketMsg msg, WTFSocketException e) {
        System.out.println(String.format(
            "occur exception from <%s> to <%s>:\nmsg => %s\n%s",
            session.getFrom(), 
            session.getTo(), 
            msg,
            e
        ));
        return true; // 如果不想中断异常派发，则返回false
    }
});

```

##### params

defaultResponse - 默认响应对象

##### return

void

- - -

<h4 id="removeDefaultResponse">removeDefaultResponse()</h4>

public static void **removeDefaultResponse**()

移除 WTFSocketSessionFactory 的默认响应对象。

##### params

void

##### return

void

- - -

<h4 id="addEventListener">addEventListener()</h4>

public static void **addEventListener**(WTFSocketEventListener listener)

添加 WTFSocketSessionFactory 事件监听者。与 Response 不同的是 Listener 可用添加多个。

```java

WTFSocketSessionFactory.addEventListener(new WTFSocketEventListener() {

    // 在框架连接就绪时调用
    @Override
    public void onConnect() {
        System.out.println("socket connect");
    }

    // 在框架连接断开时会在此处就收到事件通知
    // 如果开启了心跳包，就会在这里接受到连接断开的事件
    @Override
    public void onDisconnect() {
        System.out.println("socket disconnect");
    }

    // 当有新会话创建时会在此处收到事件通知

    @Override
    public void onNewSession(WTFSocketSession session, WTFSocketMsg msg) {
        System.out.println(String.format(
            "open new session from <%s> to <%s>:\nmsg => %s",
            session.getFrom(),
            session.getTo(),
            msg
        ));
    }
});

```

##### params

listener - 事件监听者

##### return

void

- - -

<h4 id="removeEventListener">removeEventListener()</h4>

public static void **removeEventListener**(WTFSocketEventListener listener)

移除 WTFSocketSessionFactory 事件监听者。

##### params

listener - 事件监听者

##### return

void

- - -

<h4 id="isAvailable">isAvailable()</h4>

public static boolean **isAvailable**()

查询框架是否就绪。

```java

// 该方法饭后查询时刻框架是否就绪

// 并不能准确判断框架在何时就绪

// 如果需要确定框架的确切就绪时间，请添加事件监听者

if (WTFSocketSessionFactory.isAvailable()) {
    System.out.println("socket connect");
}else {
    System.out.println("socket unconnect");
}

```

##### params

void

##### return

boolean - 就绪 ？ true ： false

- - -
