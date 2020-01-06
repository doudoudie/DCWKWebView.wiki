Welcome to the DCWKWebView wiki!

## WKWebView基础用法

最近在重构项目中的WKWebView的功能场景，现把她一些基础的功能点总结如下：  

1、主要相关类的作用介绍    

2、WKWebView的基础偏好配置   

3、WKWebView中属性和方法解析

### 一、相关类的作用介绍

WKWebView：网页的渲染与展示，通过WKWebViewConfiguration可以进行配置。

WKWebViewConfiguration：这个类专门用来配置WKWebView。

WKPreference:这个类用来进行偏好相关设置。

WKProcessPool：这个类用来配置进程池，与网页视图的资源共享有关。

WKUserContentController：这个类主要用来做native与JavaScript的交互管理。

WKUserScript：用于进行JavaScript注入。

WKScriptMessageHandler：这个类专门用来处理JavaScript调用native的方法。

WKNavigationDelegate：网页跳转间的导航管理协议，这个协议可以监听网页的活动。

WKNavigationAction：网页某个活动的示例化对象。

WKUIDelegate：用于交互处理JavaScript中的一些弹出框。

WKBackForwardList：堆栈管理的网页列表。

WKBackForwardListItem：每个网页节点对象。

### 二、WKWebView的基础偏好配置   

要创建一个WKWebView对象很简单   
```Objective-C

#import <WebKit/WebKit.h>
 //初始化
_webView = [[WKWebView alloc] initWithFrame:CGRectMake(0, 0, [UIScreen mainScreen].bounds.size.width, [UIScreen mainScreen].bounds.size.height) configuration:config];
// UI代理
_webView.UIDelegate = self;
// 导航代理
_webView.navigationDelegate = self;
// 是否允许手势左滑返回上一级, 类似导航控制的左滑返回
_webView.allowsBackForwardNavigationGestures = YES;
// 发起请求
[_webView loadRequest:request];

```

 但是, 这个UFO config又是个什么东东呢？现在就开始为添加WKWebView配置信息；
```Objective-C
//创建网页配置信息
WKWebViewConfiguration *config = [[WKWebViewConfiguration alloc] init];
        
//创建设置对象
WKPreferences *preference = [[WKPreferences alloc] init];
//最小字体大小 当将javaScriptEnabled属性设置为NO时，可以看到明显的效果
preference.minimumFontSize = 32;
//设置是否支持javaScript 默认是支持的
preference.javaScriptEnabled = NO;
// 在iOS上默认为NO，表示是否允许不经过用户交互由javaScript自动打开窗口
preference.javaScriptCanOpenWindowsAutomatically = YES;
config.preferences = preference;
        
//设置进程池
//WKProcessPool类中没有暴露任何属性和方法，配置为同一个进程池的WebView会共享数据，例如Cookie、用户凭证等;
//开发者可以通过编写管理类来分配不同维度的WebView在不同进程池中
WKProcessPool * pool = [[WKProcessPool alloc]init];
config.processPool = pool;
        
//设置内容交互控制器 用于处理JavaScript与native交互
WKUserContentController *userController = [[WKUserContentController alloc] init];
        
//自定义的WKScriptMessageHandler 是为了解决内存不释放的问题
WeakWebViewScriptMessageDelegate *weakMessageDelegate = [[WeakWebViewScriptMessageDelegate alloc] initWithDelegate:self];
        
//设置回调代理以及注册要被JS调用的方法名称
[userController addScriptMessageHandler:weakMessageDelegate name:@"JSToOC_CallBack"];
//JS注入一个测试方法
NSString *javaScriptSource = @"function userFunc(){window.webkit.messageHandlers.name.postMessage( {\"name\":\"HS\"})}";
WKUserScript *userScript = [[WKUserScript alloc] initWithSource:javaScriptSource injectionTime:WKUserScriptInjectionTimeAtDocumentStart forMainFrameOnly:YES];
[userController addUserScript:userScript];
        
config.userContentController = userController;
        
//设置数据存储store
config.websiteDataStore = [WKWebsiteDataStore defaultDataStore];
// 是使用h5的视频播放器在线播放, 还是使用原生播放器全屏播放
config.allowsInlineMediaPlayback = YES;
//设置视频是否需要用户手动播放  设置为NO则会允许自动播放
config.requiresUserActionForMediaPlayback = YES;
//设置是否允许ariPlay播放
config.allowsAirPlayForMediaPlayback = YES;
//设置选择模式 是按字符选择 还是按模块选择
config.selectionGranularity = WKSelectionGranularityCharacter;



```






