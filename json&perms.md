### 权限分配【待补全】

- 博客系统
  - 查找博客：所有人
  - 添加/更改/删除博客: blogger
  - 删除博客: admin
- 用户系统
  - 查找用户：所有人
  - 添加用户：所有人
  - 更改/删除用户: admin
- 评论系统
  - 添加/删除评论：blogger
  - 删除评论：admin
  - 查找某个博客评论：所有人
- 点赞系统
  - 点赞/取消点赞：blogger

### 各种场景下返回的JSON

- 删除博客/用户

  - 请求成功&参数合法&删除成功

  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          1
      }
  }
  ```

  - 请求成功&参数合法&数据库删除失败

  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          0
      }
  }
  ```

- 新增/更新 博客/用户

  ```json
  成功：
  {
      "code": 200,
      "msg": "success",
      "data": {
          返回博客/用户实体
      }
  }
  失败：属于下方【请求成功但参数非法】的情况
  ```

- 登录

  - 登录成功

  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          "LOGIN_SUCCESS"
      }
  }
  ```

  - 登录参数非法

  ```json
  属于下方【请求成功但参数非法】的情况
  ```

  - 登录参数合法&登陆失败

  ```json
  {
      "code": 400,
      "msg": "LOGIN_FAILED",
      "data": {
          "null"
      }
  }
  ```

- 登出

  - 成功登出

  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          "LOGOUT_SUCCESS"
      }
  }
  ```

  - 多次登出 ：属于【未登录访问需授权资源】的情况

  ```json
  {
      "code": 403,
      "msg": "FORBIDDEN",
      "data": {
          null
      }
  }
  ```

- 注册

  - 注册成功

  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          USER实体
      }
  }
  ```

  - 注册失败

  ```json
  属于下方【请求成功但参数非法】的情况
  ```

### 所有可能的json

- 请求成功并且返回数据

```json
{
    "code": 200,
    "msg": "success",
    "data": {
        ...
    }
}
```

- 请求成功但数据为空

```json
{
    "code": 200,
    "msg": "success",
    "data": {
        null
    }
}
```

- 请求成功但参数非法

```json
{
    "code": 400,
    "msg": "BAD_PARAM",
    "data": {
        null
    }
}
```

- 未授权请求需授权资源

```json
{
    "code": 401,
    "msg": "UNAUTHORIZED",
    "data": {
        null
    }
}
```

