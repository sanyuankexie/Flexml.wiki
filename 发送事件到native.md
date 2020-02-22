如果你需要监听TemplatePage上的事件，你需要在HostingView中注册你的实现。
```kotlin
hostingView.pageEventListener = object : HostingView.PageEventListener{
         override fun onEventDispatched(
                h: HostingView,
                source: View?,
                values: Array<out Any?>?
        ){
           //TODO
        }
}
```

当你在布局中编写形如下面的代码：
```
onClick="${()->{pageContext.send('link://jump.to.other.page',dataObj1,dataObj2)}}"
```
并且对应事件被触发时。你可以在native的HostingView.PageEventListener中收到这些数据。

**onEventDispatched的参数**：

* 第一个参数h就是你注册到的HostingView。
* 第二个参数source是事件源View，但是注意它是可空的，依赖于View框架实现的事件才会传入View，如点击事件（onClick）、文本变化事件（onTextChanged），其他事件如曝光事件（onVisible）只会传入null。
* 第三个参数就是你在send中发送的数据，它将原封不动的装在数组里传递到native中。
```
        fun onEventDispatched(
                h: HostingView,
                source: View?,
                values: Array<out Any?>?
        )
```
值得注意的是onEventDispatched不区分事件类型和来源，所以需要您在send时自己发送对应的标记供native识别，如上面send调用中的第一个参数`'link://jump.to.other.page'`。
