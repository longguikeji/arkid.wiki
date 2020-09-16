FORMAT: 1A

# ArkID 2.0
|Q|A|
|----|----|
|namespace|/api/v1/|
|docs|/api/v1/docs/|
|token|以`HTTP_AUTHORIZATION`: `Token {%token%}` 形式置于请求头中| 

_请求头token支持自定义？_

# Group User Center

个人服务中心

## 注册 [/ucenter/register/]

### 账号注册 [POST]

## 登录 [/ucenter/login/]

### 账号登录 [POST]

请求头中无需`HTTP_AUTHORIZATION`字段

## 个人资料 [/ucenter/profile/]

### 查询个人资料 [GET]

### 更新个人资料 [PATCH]

## 账号密码 [/ucenter/password/]

### 更新密码 [PUT]

## 联系方式 [/ucenter/contact/]

### 更新联系方式 [PATCH]

包括手机号、邮箱

## 账号权限 [/ucenter/permission/]

### 查询个人权限 [GET]

## 账号角色 [/ucenter/role/]

### 查询个人角色 [GET]

## 用户资料 [/ucenter/user/{username}/]

### 查询用户资料 [GET]

# Group User

用户管理模块

## 新建、查询用户 [/user/]

### 创建新用户 [POST]

### 查询所有用户 [GET]

## 指定用户 [/user/{username}/]

### 查询用户资料 [GET]

### 更新用户资料 [PATCH]

### 删除用户资料 [DELETE]

## 所在用户组 [/user/{username}/group/]

### 查询所在用户组 [GET]

### 更新所在用户组 [PATCH]

## 账号密码 [/user/{username}/password/]

### 更新账号密码 [PATCH]

# Group Group

用户组管理模块

## 所有用户组 [/group/]

### 查询所有用户组 [GET]

## 指定用户组 [/group/{uuid}/]

### 查询用户组信息 [GET]

### 更新用户组信息 [PATCH]

### 删除用户组信息 [DELETE]

## 用户组+子孙 [/group/{uuid}/list/]

### 查询用户组+子孙 [GET]

## 用户组+子孙的树结构 [/group/{uuid}/tree/]

### 查询用户组+子孙 [GET]

## 子用户组 [/group/{uuid}/group/]

### 查询子用户组 [GET]

### 创建子用户组 [POST]

### 更新子用户组 [PATCH]

## 用户组成员 [/group/{uuid}/user/]

### 查询成员 [GET]

### 更新成员 [PATCH]

# Group permission

权限管理模块

## 所有权限 [/permission/]

### 查询所有权限 [GET]

### 创建新权限 [POST]

## 指定权限 [/permission/{uuid}/]

### 查询指定权限 [GET]

### 更新指定权限 [PATCH]

## 指定用户 [/permission/user/{username}/]

### 查询指定用户的所有权限 [GET]

### 更新指定用户的权限 [PATCH]

## 指定用户组 [/permission/group/{uuid}/]

### 查询用户组所有权限 [GET]

### 更新用户组权限 [PATCH]

## 指定角色 [/permission/role/{uuid}/]

### 查询指定角色的所有权限 [GET]

### 更新指定角色的权限 [PATCH]

## 权限+子孙 [/permission/{uuid}/list/]

### 查询权限+子孙 [GET]

## 权限+子孙的树结构 [/permission/{uuid}/tree/]

### 查询权限+子孙 [GET]

## 子权限 [/permission/{uuid}/permission/]

### 查询子权限 [GET]

### 创建子权限 [POST]

### 更新子权限 [PATCH]

# Group Role

角色管理模块

## 所有角色 [/role/]

### 查询所有角色 [GET]

### 创建新角色 [POST]

## 指定角色 [/role/{uuid}/]

### 查询角色信息 [GET]

### 更新角色信息 [PATCH]

### 删除角色信息 [DELETE]

## 角色权限集合 [/role/{uuid}/permission/]

### 查询权限集合 [GET]

### 更新权限集合 [PATCH]

## 指定用户 [/role/user/{username}/]

### 查询指定用户的所有角色 [GET]

### 更新指定用户的角色 [PATCH]

## 指定用户组 [/role/group/{uuid}/]

### 查询用户组所有角色 [GET]

### 更新用户组角色 [PATCH]

## 角色+子孙 [/role/{uuid}/list/]

### 查询角色+子孙 [GET]

## 角色+子孙的树结构 [/role/{uuid}/tree/]

### 查询角色+子孙 [GET]

## 子角色 [/role/{uuid}/role/]

### 查询子角色 [GET]

### 创建子角色 [POST]

### 更新子角色 [PATCH]

# Group Config

## 新建、查询实体字段 [/config/entity_field/]

### 创建新实体字段 [POST]

### 查询所有实体字段 [GET]

## 指定实体字段 [/config/entity_field/{uuid}/]

### 查询实体字段 [GET]

### 更新实体字段 [PATCH]

### 删除实体字段 [DELETE]
