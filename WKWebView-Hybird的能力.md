
### WKWebView Hybird的能力

在项目过程中，难免会被要求有原生和JS的交互，并且原生和JS的交互方式也不止一种 比如：假跳转的请求拦截、弹窗拦截、JS上下文注入。我这里笔记的是WKWebView官方推荐的WKScriptMessageHandler JS注入的方式。我会从下面三个方面笔记学习。

1、WKWebView Hybird理论性说明

2、WKWebView的复用

3、简单的工程应用

### 一、WKWebView Hybird理论性的说明

Hybird App的本质，是在原生App中，使用Webview作为容器直接承载web页面。最核心的点就是Native和H5之间的双向通讯层，其实这里也可以理解为我们需要一套跨语言通讯方案，来完成Native与JavaScript的通讯。这个方案就是JsBridge。

那么她又分为：

##### (一) JavaScript通知Native  

当在初始化WKWebView的时候，通过给他添加配置信息，就可以让他拥有被JavaScript回调通知的能力。 代码如下：

```Objective-C
//  初始化wkWebView
wkWebView = [[DCWKWebView alloc] initWithFrame:CGRectZero configuration:[self wkWebViewConfiguration]];


// 为wkWebView添加的配置信息
- (WKWebViewConfiguration *)wkWebViewConfiguration {
    
    WKWebViewConfiguration *configuration = [[WKWebViewConfiguration alloc] init];
    configuration.userContentController = [WKUserContentController new];
    // 给wkWebView绑定了一个DCJSBridgeHandler的代理类
    [configuration.userContentController addScriptMessageHandler:[[DCJSBridgeHandler alloc] initWithDelegate:self] name:@"DCJSBridge"];
    
    if (@available(iOS 11.0, *)) {
        [configuration setURLSchemeHandler:[[CustomURLSchemeHandler alloc] init] forURLScheme:[DCWKWebViewConfig sharedInstance].customURLScheme];
    } else {
        // Fallback on earlier versions
    }
    
    //3.视频播放相关
    if ([configuration respondsToSelector:@selector(setAllowsInlineMediaPlayback:)]) {
        [configuration setAllowsInlineMediaPlayback:YES];
    }
    
    configuration.selectionGranularity = WKSelectionGranularityDynamic;
    
    return configuration;
}

```

在DCJSBridgeHandler类中, 通过实现WKScriptMessageHandler下的一个代理方法, 来达到响应JavaScript的目的。 代码如下：   

```Objective-C

- (void)userContentController:(WKUserContentController *)userContentController didReceiveScriptMessage:(WKScriptMessage *)message
{
    NSLog(@"%@",NSStringFromSelector(_cmd));
    
    if ([message.name isEqualToString:@"DCJSBridge"]) {
        if ([message.body isKindOfClass:[NSDictionary class]]) {
            NSMutableDictionary *params = [[NSMutableDictionary alloc] initWithDictionary:message.body];
            //target-action
            //业务功能名称
            NSString *functionName = [params objectForKey:@"functionName"];
            NSLog(@"%@", functionName);
            //参数
            NSDictionary *args = [params objectForKey:@"message"];

            这里的functionName和args就是从JavaScript那边穿透传过来的。

           if([functionName isEqualToString:@"testJSBridge"]){
                // 具体业务实现
            }
        }
    }
}

```

那么是不是开始好奇，JS是咋样做的呢？？  请看:

```Objective-C

<script async>
        
        function testJSBridge()
        {
            DCJSBridge.bridgeHandler("testJSBridge",{'name':'dengdeng','age':'18'},function(result){
                                     
                                     });
        }

</script>

由于JS短板，具体的JSBridge记录在demo工程中。

```

以上就实现了一个简单的JS通过JSBridge触发回调到了原生的OC类中的能力，并且成功传参。


##### (二) Native通知JavaScript

这个就也简单，wkWebview是有提供直接注入JS的功能， 所以Native通知JavaScript就依赖于此。

```

- (void)evaluateJavaScript:(NSString *)javaScriptString completionHandler:(void (^ _Nullable)(_Nullable id, NSError * _Nullable error))completionHandler;

```

### 二、WKWebView的复用

按理说这个和Hybird有什么关系，但是Hybird的性能也一直是大家关注的重点之一。那么复用WebView多少在性能上都是有多改良的，所以就放在这里简单说下。
 

