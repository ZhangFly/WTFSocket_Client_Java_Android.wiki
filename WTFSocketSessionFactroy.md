wtf.socket

# WTFSocketSessionFactory

创建 WTFSocketSession 会话的工厂，会话工厂管理所有 WTFSocketSession。

框架init()时会默认创建一个到服务器的会话: WTFSocketSessionFactory.SERVER，WTFSocketSessionFactory.SERVER 的消息总是最优先发送。

框架deInit()/reInit()时不会关闭已经打开的session，也不会清空session中的待发送消息，当框架就绪时会自动将自动将消息发送出去。

框架为异步起动，如果需要观察框架是否启动成功可以使用以下两种方法：

```java

// 调用 WTFSocketSessionFactory.isAvailable()

// 只能获取框架当前状态，无法准确判断框架什么时候就绪

if(WTFSocketSessionFactory.isAvailable()) {

    System.out.println("framework is available");

}else {

    System.out.println("framework is unavailable");

}

// 添加事件监听者

// 一旦框架就绪，立刻调用

WTFSocketSessionFactory.addEventListener(new WTFSocketEventListener() {

    @Override

    public void onConnect() {

        System.out.println("framework is available");

    }

});

```