## Provision 简介
Provision 英文直译是供给的意思, 在日常工作中, 当员工入职时, 需要给员工在系统中建立账号, 员工离职时需要删除员工账号, 回收权限, 当员工组织关系变动时,
也需要更新对应的员工资料和权限, 以往这些都需要HR或者IT部门手工的方式来维护员工信息, 如果企业内部存在各种不同系统, 这样手工的方式不仅工作量大, 而且可能会遗漏等,
导致安全问题, 通过自动化Provision和Deprovision, 统一在ArkID中维护员工资料, 自动同步到第三方APP, 能够大大减少手工维护的劳动量和由于人工疏忽造成的安全问题.
其次, 虽然通过各种标准协议(OAuth, OIDC, SAML, CAS等) 可以实现在不同APP之间实现单点（SSO）登录, 但是有些APP的正常运行仍然需要维护员工资料使系统得以正常运行 

## 同步协议： SCIM
以标准Restful Api的方式实现系统间User, Group的同步

协议内容见： 
* https://datatracker.ietf.org/doc/html/rfc7644
* https://datatracker.ietf.org/doc/html/rfc7643
 
## 同步类型
上游App同步到ArkId

ArkID同步到下游APP
 
## 同步实现原理
* 同一APP只能选择上游同步或者下游同步类型
* ArkID作为客户端调用第三方App实现的Scim服务端API, 以实现User, Group的同步
* 在App下配置Provisioning, 主要配置项如下： 
  * 同步哪些User和Group 
    * 如果同步类型为上游APP同步到ArkID, 默认同步上游APP所有用户和Group到ArkID
    * 如果同步类型为ArkID同步数据到App 
      * 同步分配到这个应用的User和Group
  * Scim 服务端Base Url 
  * Scim 服务端认证方式: 
    * Basic Auth
    * Token Auth
  * Profile 编辑（配置第三方APP具体哪些属性，主要是属性名以及对应到Scim协议的Path），属性分两种: 
    * Base attribute
    * Custom  attribute (此为在Scim协议中定义的扩展属性, 注意与ArkID的Custom attribute不同, 如果ArkID固有的属性中没有与之对应的属性, 需要在ArkID中添加自定义属性)
    * 自定义属性包含以下字段 
      * displayName
      * scimPath
 
  * Profile Mapping （主要是决定第三方APP哪些属性同步到ArkID或者ArkID同步哪些属性同步到第三方APP），Mapping 包含如下内容 
    * source attribute
    * target attribute

如果同步类型为APP->ArkID, 那么source attribute 为APP的属性, target attribute为ArkID的属性

如果同步类型为ArkID->App, 那么反之 通过定时任务的方式运行Provision Service去读取Provisioning配置, 实现User和Group的同步

同步方式分为: 
* 全量同步
* 增量同步
 
## django 模型建立 
* APP
* Provisioning Config
* Profile
* Profile Mapping