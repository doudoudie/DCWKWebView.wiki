
## WKWebView打开H5优化方案

在iOS加载一个H5网页的时候，用户首先看到的都是先白屏，然后在才渲染展示出数据。   
其中的缘由是因为加载一个H5需要经过以下如此之多的步骤：    

初始化 webview -> 请求页面 -> 下载数据 -> 解析HTML -> 请求 js/css 资源 -> dom 渲染 -> 解析 JS 执行 -> JS 请求数据 -> 解析渲染 -> 下载渲染图片

由于在 dom 渲染前的用户看到的页面都是白屏，优化思路具体也是去分析在 dom 渲染前每个步骤的耗时，去优化性价比最高的部分。这里面既有前端能做的优化，又有客户端能做的优化，前端这个需要前端那边配合，暂且不说，客户端能做的优化思路大概这样：

1、预加载: 能够预加载的，就提前预加载。 前面有讲到webview的复用池，其实也有类似的意思 。

2、拦截请求: 能够缓存的就尽量缓存，用空间换时间。拦截 h5 页面的所有资源请求，包括 html、css/js，图片、数据等，由客户端来接管资源的缓存策略(包括缓存的最大空间占用，缓存的淘汰算法、缓存过期等策略)。

3、离线下载: 把所有资源文件（js/css/html等）整合成zip包，一次性下载至本地，使用SSZipArchive解压到指定位置，更新version即可。 此外，下载时机在app启动和前后台切换都做一次检查更新，效果更好。

4、WebView性能优化总结

#### 一、预加载

前面讲到的webview复用池的原理，就跟这个非常相似，在这里就不在展开细说。

#### 二、拦截请求 

在 iOS11 及其以上系统上, 可以用WKWebView 提供的 setURLSchemeHandler 方法添加自定义的 Scheme，然后就可以在 WKURLSchemeHandler 协议里面拦截所有的自定义请求了(包括 html、css/js，图片、数据等)。

具体代码如下：

在配置wkwebview的时候 需要设置setURLSchemeHandler : 

```Objective-C

if (@available(iOS 11.0, *)) {
        [configuration setURLSchemeHandler:[[CustomURLSchemeHandler alloc] init] forURLScheme:[DCWKWebViewConfig sharedInstance].customURLScheme];
    } else {
        // Fallback on earlier versions
    }

```

然后在具体的实现代理协议里面拦截请求的主要代码如下 : 

```Objective-C

- (void)webView:(WKWebView *)webView startURLSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask
API_AVAILABLE(ios(11.0)){
    
    // 异步栅栏调用设置数据
    dispatch_barrier_async(_readWriteQueue, ^{
        [self.holdUrlSchemeTasks setObject:@(YES) forKey:urlSchemeTask.description];
    });
    NSDictionary *headers = urlSchemeTask.request.allHTTPHeaderFields;
    NSString *accept = headers[@"Accept"];
    
    //当前的requestUrl的scheme都是customScheme
    NSString *requestUrl = urlSchemeTask.request.URL.absoluteString;
    NSString *fileName = [self creatCacheKey:urlSchemeTask];
    
    //Intercept and load local resources.
    if ((accept.length >= @"text".length && [accept rangeOfString:@"text/html"].location != NSNotFound)) {//html 拦截
        [self loadLocalFile:fileName urlSchemeTask:urlSchemeTask];
    }
    else if ([self isMatchingRegularExpressionPattern:fileName]) {//js、css
        [self loadLocalFile:fileName urlSchemeTask:urlSchemeTask];
    } else if (accept.length >= @"image".length && [accept rangeOfString:@"image"].location != NSNotFound) {//image
        NSString *replacedStr = [requestUrl stringByReplacingOccurrencesOfString:self.customURLScheme withString:@"https"];
        NSString *key = [[SDWebImageManager sharedManager] cacheKeyForURL:[NSURL URLWithString:replacedStr]];
        [self.webManager.imageCache queryDiskCacheForKey:key done:^(UIImage *image, SDImageCacheType cacheType) {
            if (image) {
                NSData *imgData = UIImageJPEGRepresentation(image, 1);
                NSString *mimeType = [self getMimeTypeWithFilePath:fileName] ?: @"image/jpeg";
                [self resendRequestWithUrlSchemeTask:urlSchemeTask mimeType:mimeType requestData:imgData];
            } else {
                [self loadLocalFile:fileName urlSchemeTask:urlSchemeTask];
            }
        }];
    }else if ([accept hasPrefix:@"application/json,"]) {//忽略
        [self requestRomoteWithUrlSchemeTask:urlSchemeTask fileName:fileName];
    }
    else {//return an empty json.
        NSData *data = [NSJSONSerialization dataWithJSONObject:@{ } options:NSJSONWritingPrettyPrinted error:nil];
        [self resendRequestWithUrlSchemeTask:urlSchemeTask mimeType:@"text/html" requestData:data];
    }
}

- (void)webView:(WKWebView *)webView stopURLSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask  API_AVAILABLE(ios(11.0)){
    dispatch_barrier_async(_readWriteQueue, ^{
        [self.holdUrlSchemeTasks setObject:@(NO) forKey:urlSchemeTask.description];
    });
}

//Load local resources, eg: html、js、css...
- (void)loadLocalFile:(NSString *)fileName urlSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask API_AVAILABLE(ios(11.0)){
    if (fileName.length == 0 || !urlSchemeTask) {
        return;
    }
    
    //If the resource do not exist, re-send request by replacing to http(s).
    NSString *filePath = [[DCWKResource sharedInstance].resourcePath stringByAppendingPathComponent:fileName];
    if (![[NSFileManager defaultManager] fileExistsAtPath:filePath]) {
        [self requestRomoteWithUrlSchemeTask:urlSchemeTask fileName:fileName];
    } else {
        NSData *data = [NSData dataWithContentsOfFile:filePath options:NSDataReadingMappedIfSafe error:nil];
        [self resendRequestWithUrlSchemeTask:urlSchemeTask mimeType:[self getMimeTypeWithFilePath:filePath] requestData:data];
    }
}

- (void)resendRequestWithUrlSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask
                              mimeType:(NSString *)mimeType
                           requestData:(NSData *)requestData  API_AVAILABLE(ios(11.0)) {
    if (!urlSchemeTask || !urlSchemeTask.request || !urlSchemeTask.request.URL) {
        return;
    }
    if([[self objectHoldUrlSchemeTasksForKey:urlSchemeTask.description]  isEqual: @(NO)]) return;
    NSString *mimeType_local = mimeType ? mimeType : @"text/html";
    NSData *data = requestData ? requestData : [NSData data];
    NSURLResponse *response = [[NSURLResponse alloc] initWithURL:urlSchemeTask.request.URL
                                                        MIMEType:mimeType_local
                                           expectedContentLength:data.length
                                                textEncodingName:@"utf-8"];
    [urlSchemeTask didReceiveResponse:response];
    [urlSchemeTask didReceiveData:data];
    [urlSchemeTask didFinish];
}

- (void)requestRomoteWithUrlSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask fileName:(NSString *)fileName API_AVAILABLE(ios(11.0)){
    
    if([[self objectHoldUrlSchemeTasksForKey:urlSchemeTask.description] isEqual: @(NO)]) return;
    
    NSString *filePath = [[DCWKResource sharedInstance].resourcePath stringByAppendingPathComponent:fileName];
    NSString *requestUrl = urlSchemeTask.request.URL.absoluteString;
    if ([requestUrl hasPrefix:self.customURLScheme]) {
        requestUrl = [requestUrl stringByReplacingOccurrencesOfString:self.customURLScheme withString:@"https"];
    }
    
    NSMutableURLRequest *request = [NSMutableURLRequest requestWithURL:[NSURL URLWithString:requestUrl]];
    
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    // 设置请求超时为30秒钟
    configuration.timeoutIntervalForRequest = 15;
    // 设置在流量情况下是否继续请求
    configuration.allowsCellularAccess = YES;
    // 设置请求的header
    configuration.HTTPAdditionalHeaders = @{@"Accept": @"text/html,application/json,text/json,text/javascript,text/plain,application/javascript,text/css,image/svg+xml,application/font-woff2,font/woff2,application/octet-stream",
                                            @"Accept-Language": @"en"};
    
    NSURLSession *session = [NSURLSession sessionWithConfiguration:configuration];
    
    NSURLSessionDataTask *dataTask = [session dataTaskWithRequest:request completionHandler:^(NSData * _Nullable data, NSURLResponse * _Nullable response, NSError * _Nullable error) {
        
        if([[self objectHoldUrlSchemeTasksForKey:urlSchemeTask.description]  isEqual: @(NO)]) { return; }
        
        [urlSchemeTask didReceiveResponse:response];
        [urlSchemeTask didReceiveData:data];
        if (error) {
            [urlSchemeTask didFailWithError:error];
        } else {
            [urlSchemeTask didFinish];
            
            NSString *accept = urlSchemeTask.request.allHTTPHeaderFields[@"Accept"];
            if (!(accept.length >= @"image".length && [accept rangeOfString:@"image"].location != NSNotFound)) { //图片不下载
                [data writeToFile:filePath atomically:YES];
            }
        }
    }];
    [dataTask resume];
    [session finishTasksAndInvalidate];
}

```

这样就实现了通过拦截请求的方式，把所有资源请求，包括 html、css/js，图片、数据等下载到本地，然后通过加载本地数据的方式,把数据[urlSchemeTask didReceiveResponse:response]给到wkwebview。这里还有一点不合理就是随着预览被下载的文件会越来越多，并没有缓存淘汰机制。这个后续会逐步完善。

#### 这里需要特别说明的是 : 
iOS11以下 :      
虽然NSURLProtocol也可以通过注册 http(s) scheme拦截监听每一个URL Loading System中发出request请求.  
(因为WKWebView 在独立进程里执行网络请求。一旦注册 http(s) scheme 后，网络请求将从 Network Process 发送到 App Process，这样 NSURLProtocol 才能拦截网络请求),  
 
但是在 WebKit2 的设计里使用 MessageQueue 进行进程之间的通信，Network Process 会将请求 encode 成一个 Message，然后通过 IPC（进程间通信） 发送给 App Process。出于性能的原因，encode 的时候 将HTTPBody 和 HTTPBodyStream 这两个字段丢弃掉 。   
因此，如果通过 registerSchemeForCustomProtocol 注册的 http(s) scheme, 在发起 http(s)请求时都会通过 IPC 传给主进程 NSURLProtocol 处理，导致 post 请求 body 被清空 。

并且NSURLProtocol的拦截方式是通过私有api, 审核有风险。    

### 三、离线下载 

这个也比较容易理解，原理上面已经有提及，具体下载离线zip包代码如下:   

```Objective-C
//获取沙盒中的Library/Caches/路径
 NSString *dirPath = [self 沙盒路径读取];// 根据独立的业务区分，沙盒路径也与其相关 
 NSFileManager *fileManager = [NSFileManager defaultManager];
NSURLSession *session = [NSURLSession sharedSession];
NSURLSessionDownloadTask *downLoadTask = [session downloadTaskWithRequest:request completionHandler:^(NSURL * _Nullable location, NSURLResponse * _Nullable response, NSError * _Nullable error) {
  if (!location) {
      return ;
  }
  //下载成功，移除旧资源 (建议增量更新 这里就不需要删除旧资源. 如果的确有用不到的文件了 可以通过其他的方式移除)
  [fileManager removeFileAtPath:dirPath fileExtesion:nil];
  
  //脚本临时存放路径
  NSString *downloadTmpPath = [NSString stringWithFormat:@"%@pkgfile_%@.zip", NSTemporaryDirectory(), version];
  // 文件移动到指定目录中
  NSError *saveError;
  [fileManager moveItemAtURL:location toURL:[NSURL fileURLWithPath:downloadTmpPath] error:&saveError];
  //解压zip
  BOOL success = [SSZipArchive unzipFileAtPath:downloadTmpPath toDestination:dirPath];
  if (!success) {
      LogError(@"pkgfile: unzip file error");
      [fileManager removeItemAtPath:downloadTmpPath error:nil];
      [fileManager removeFileAtPath:dirPath fileExtesion:nil];
      return;
  }
  //更新版本号 xxxx
  //清除临时文件和目录
  [fileManager removeItemAtPath:downloadTmpPath error:nil];
}];
[downLoadTask resume];
[session finishTasksAndInvalidate];

```

当然，上述中关于具体业务的区分方式以及增量版本的迭代等都和后端以及Web端息息相关，所以也需要他们的协助。

### 四、WebView性能优化总结

一个网页的加载过程，native、网络、后端处理、CPU都会参与，各自都有必要的工作和依赖关系；让他们相互并行处理而不是相互阻塞才能让网页加载更快：

WebView初始化慢，就随时初始化好一个WebView待用 。    
WebView加载慢，可以在初始化同时先请求数据，让后端和网络不要闲着。     
脚本执行慢，就让脚本在最后运行，不阻塞页面解析。      
同时，合理的预加载、预缓存可以让加载速度的瓶颈更小。     
DNS和链接慢，想办法复用客户端使用的域名和链接。        
点击WebView，click通常会有大约300ms的延迟，解决方法：使用fastclick一般可以解决这个问题     
使用position: sticky可以做到元素吸顶。



### 参考资料    

http://www.cocoachina.com/articles/89994
https://tech.meituan.com/2017/06/09/webviewperf.html






