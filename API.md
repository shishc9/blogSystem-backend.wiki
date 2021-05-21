待补全。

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



### `/` 下的API【已更新】

定义在 `src/main/java/icu/shishc/controller/LoginController.java` 中。

- `POST login`

  > 权限级别：anon所有人

  用户登录

  | name             | dscp   |
  | ---------------- | ------ |
  | username: String | 用户名 |
  | pwd: String      | 密码   |

- `GET logout`

  > 权限级别：authc认证

  用户登出

  | name【该方法无参数】 | dscp |
  | -------------------- | ---- |

- `GET noauth`

  > 权限级别：anon所有人

  未授权页面

  | name【该方法无参数】 | dpsc |
  | -------------------- | ---- |

- `POST join`

  > 权限级别：所有人

  注册用户
  
  | name               | dscp                                               |
  | ------------------ | -------------------------------------------------- |
  | username: String   | 用户名                                             |
  | pwd: String        | 密码                                               |
  | userIdentity: Enum | 用户身份【默认是blogger】【BLOGGER：0， ADMIN：1】 |
  | age: int           | 年龄                                               |
  | gender: String     | 性别                                               |
  | email: String      | 邮箱                                               |

定义在 `src/main/java/icu/shishc/controller/MyErrorController.java` 中。

- `error`

### `/test/` 下的API  【已更新】

定义在 `src/main/java/icu/shishc/controller/MyTestController.java` 中。

- `GET /test/returnString` 	

  > 返回一个字符串

- `GET /test/testString(s: string)`    

  > 接收一个字符串

- `GET /test/testBlog`   

  > 返回一个Blog

- `GET /test/test404`  

  > 返回一个JSON(404, "hello404");

### `/blogs/` 下的API  【已更新】

定义在 `src/main/java/icu/shishc/controller/BlogController.java` 中。

- ``GET /blogs/square``
  
  > 权限级别：anon
  
  获取博客广场
  
  | name      | description           |
  | --------- | --------------------- |
  | page: int | 分页页码，default = 1 |
  | size: int | 分页大小，default = 5 |
  
  **Response:**
  
  ```json
  {
      "code": 200,
      "msg": "success",
      "data": {
          ...
      }
  }
  ```
  
- `GET /blogs/u/{userId}`
  
  > 权限级别：anon
  
  获取某一用户的博客列表
  
  | name         | description |
  | ------------ | ----------- |
  | page: int    | default = 1 |
  | size: int    | default = 5 |
  | userId: int | 用户ID      |
  
- `GET /blogs/{title}`
  
  > 权限级别：anon
  
  通过标题查找博客
  
  | name          | dscp     |
  | ------------- | -------- |
  | title: string | 博客标题 |
  
- `GET /blogs/u/{userId}/{status}`
  
  > 权限级别：anon
  
  获取某一用户的某种状态的博客
  
  | name         | dscp                                 |
  | ------------ | ------------------------------------ |
  | page: int    | default = 1                          |
  | size: int    | default = 5                          |
  | userId: long | 用户ID                               |
  | status: int  | 0: PUBLIC,  1:PRIVATE,  ELSE:ILLEGAL |
  
- `GET /blogs/u/{userId}/{bid}/previous`
  
  > 权限级别：anon
  
  获取某用户某篇博客的上一篇博客
  
  | name   | dscp   |
  | ------ | ------ |
  | bid    | 博客ID |
  | userId | 用户ID |
  
- `GET /blogs/u/{userId}/{bid}/next`
  
  > 权限级别：anon
  
  获取某用户某篇博客的下一篇博客
  
  | name         | dscp   |
  | ------------ | ------ |
  | bid: long    | 博客ID |
  | userId: long | 用户ID |
  
- `POST /blogs/blog`
  
  > 权限级别：authc
  >
  > 这个接口的参数是一个实体Blog，下面是字段具体含义
  
  发布一篇博客
  
  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | userId: long    | 博客所属的用户ID                |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |
  
- `POST /blogs/blog`
  更新一篇博客

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | bid: long       | 要修改的博客id                  |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |

- `GET /blogs/blog`
  删除一篇博客

  | name | dscp           |
  | ---- | -------------- |
  | bid  | 要删除的博客id |

### `/users/` 下的API【已更新】

定义在 `src/main/java/icu/shishc/controller/UserController.java` 中。

- `GET /users/{username}`

  用户名查找用户

  | name             | dscp           |
  | ---------------- | -------------- |
  | username: String | 待查找的用户名 |

- `PUT /users/user`

  更新一个用户【该方法的参数是一个user实体】

  | name             | dscp                                           |
  | ---------------- | ---------------------------------------------- |
  | userId: Long     | 用户id【数据库中永远不变】，用来查找用户的字段 |
  | username: String | 修改后的用户名                                 |
  | age: int         | 修改后的年龄                                   |
  | gender: String   | 修改后的性别                                   |
  | email: String    | 修改后的邮箱                                   |
  
- `DELETE /users/user`

  删除用户

  | name         | dscp           |
  | ------------ | -------------- |
  | userid: Long | 待删除的用户id |

- `GET /users/management`

  > 权限级别：admin

  管理用户：获取所有用户

- `PUT /users/pass_change`

  > 权限级别：admin，blogger

  修改密码

  | name                | dscp           |
  | ------------------- | -------------- |
  | oldPassword: String | 旧密码         |
  | userId: Long        | 修改密码用户id |
  | newPassword: String | 新密码         |

### `/comments/` 下的API【已更新】

定义在 `src/main/java/icu/shishc/controller/CommentController.java` 中。

- `GET /comments/{bid}`

  > 权限级别：所有人

  获取某一篇博客的评论

  | name      | dscp   |
  | --------- | ------ |
  | bid: Long | 博客id |

- `POST /comments/comment`

  > 权限级别：blogger

  发布评论 【参数为评论实体】

  | name                  | dscp                                                         |
  | --------------------- | ------------------------------------------------------------ |
  | blogId: Long          | 评论所属博客id                                               |
  | username: String      | 评论发布者id                                                 |
  | content: String       | 评论内容                                                     |
  | parentCommentId: Long | 评论所属的评论ID【一级评论该字段为0，二级及一下评论为所属评论的ID】 |

- `DELETE /comments/comment`

  > 权限级别：blogger、admin

  删除评论【删除评论同时也会删除其所有附属评论】

  | name      | dscp           |
  | --------- | -------------- |
  | cid: Long | 待删除的评论id |

### /likes/下的API【已更新】

定义在`src/main/java/icu/shishc/controller/LikeController.java`中。

- `POST /likes/like`

  > 权限级别：blogger

  点赞

  | name      | dscp             |
  | --------- | ---------------- |
  | bid: Long | 点赞博客的博客id |
  | uid: Long | 点赞人的用户id   |

- `DELETE /likes/like`

  > 权限级别：blogger

  取消点赞

  | name      | dscp             |
  | --------- | ---------------- |
  | bid: Long | 取消点赞的博客id |
  | uid: Long | 用户id           |

  