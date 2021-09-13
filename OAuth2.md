OAuth2是目前最流行的授权机制，用来授权第三方应用，获取用户数据。
![image.png](https://cdn.nlark.com/yuque/0/2021/png/12498697/1620457295385-a68b75ec-1eac-4fb5-9a3e-7708de17bdaf.png#clientId=uc473a215-656c-4&from=paste&height=471&id=u46cf26f4&margin=%5Bobject%20Object%5D&name=image.png&originHeight=942&originWidth=1920&originalType=binary&size=61927&status=done&style=none&taskId=u4dc051b3-49f5-48cd-8cc3-1e95652a598&width=960)

OAuth2协议主要有**四个主体：**

- **AS (authorization server): 授权服务器**，它认证RO的身份，为RO提供授权审批流程，并最终颁发授权令牌(Access Token)。ArkId是授权服务器。
- **RO (resource owner): 资源所有者**，对资源具有授权能力的人。
- **Client: 第三方应用**，它获得RO的授权后便可以去访问RO的资源。
- **RS (resource server): 资源服务器**，它存储资源，并处理对资源的访问请求。



### OAuth2的运行流程：

1. 用户打开客户端以后，客户端要求用户给予授权。
1. 用户同意给予客户端授权。
1. 客户端使用上一步获得的授权，向认证服务器申请令牌。
1. 认证服务器对客户端进行认证以后，确认无误，同意发放令牌。
1. 客户端使用令牌，向资源服务器申请获取资源。
1. 资源服务器确认令牌无误，同意向客户端开放资源。

### [接入文档](https://www.yuque.com/longguikeji/arkid2/gt5rdm)


更多OAuth2内容，可以参考[协议规范](https://tools.ietf.org/html/rfc6749)。
