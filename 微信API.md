
## 初始化Weixin对象 ##
``` java
Weixin weixin = new Weixin("weixin.AppID", "weixin.AppSecret", "http://example.com/weixin/redirect", "weixin.Token");
```
这里需要注意weixin对象不能每次调用api的时候重新创建,可以作为bean缓存起来.因为微信里的`access_token`,`jsapi_ticket`,`api_ticket`都有调用的次数限制默认过期时间为7200秒,Weixin对象里面已经做了缓存处理,所以不能每次调用api的时候创建weixin对象.

第三个参数是`redirectUrl`这个是在网页授权获取用户基本信息的时候重定向的回调链接地址,这个可以不指定.可以在调用 `获取Authorization Code` 的时候再制定.

## 获取access token ##
``` java
AccessToken accessToken = weixin.getAccessToken();
String token = accessToken.getToken();
```

## 获取jsapi_ticket ##
``` java
JSApiTicket jsApiTicket = weixin.getJsApiTicket();
String jsApiTicket.getTicket();
```
