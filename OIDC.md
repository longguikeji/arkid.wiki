在选择一种**认证授权模式**前，建议先理解[**OAuth 2.0**](https://www.yuque.com/longguikeji/arkid2/cn5c5p)和**OpenID Connect**协议，有助于选择最适合你的应用的授权模式。

OIDC是OpenID Connect的简称，OIDC=(Identity, Authentication) + OAuth 2.0。它在OAuth2上构建了一个身份层，是一个基于OAuth2协议的身份认证标准协议。我们都知道OAuth2是一个授权协议，它无法提供完善的身份认证功能，**OIDC使用OAuth2的授权服务器来为第三方客户端提供用户的身份认证**，并把对应的身份认证信息传递给客户端，且可以适用于各种类型的客户端（比如服务端应用，移动APP，JS应用），且完全兼容OAuth2，也就是说你搭建了一个OIDC的服务后，也可以当作一个OAuth2的服务来用。ArkID 支持 OIDC。
![image.png](https://cdn.nlark.com/yuque/0/2021/png/12498697/1620610818702-faa772f1-f7f3-4251-be4b-c66527f7aafb.png#clientId=uc94fb783-f725-4&from=paste&height=471&id=u9b0bf4df&margin=%5Bobject%20Object%5D&name=image.png&originHeight=942&originWidth=1920&originalType=binary&size=79831&status=done&style=none&taskId=ub3be9e27-e8c6-426c-aead-687812d0610&width=960)


在[OIDC 规范](https://openid.net/connect/)中，有些名词与 OAuth 2.0 有区别：

- **OpenID Provider**，指授权服务器，负责签发 Id Token。ArkID是 OpenID Provider。
- **终端用户**，Id Token 的信息中会包含终端用户的信息。
- **调用方**，请求 Id Token 的应用。
- **Id Token**由 OpenID Provider 颁发，包含关于终端用户的信息字段。
- **Claim**指终端用户信息字段。



OIDC 的授权流程与 OAuth 2.0 一样，主要区别在于 OIDC 授权流程中会额外返回 Id Token。
