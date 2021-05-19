待补全。

### 各种场景下返回的json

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
      "code": 401,
      "msg": "UNAUTHORIZED",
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



### `/` 下的API

定义在 `src/main/java/icu/shishc/controller/LoginController.java` 中。

- `login(username: string, pwd: string)`

- `GET index`

- `logout`

- `GET noAuth`

- `register{username: string, password: string, userIdentity: "TOURIST" | "BLOGGER", age: number, gender: string, hobby: string, email: string}`

定义在 `src/main/java/icu/shishc/controller/MyErrorController.java` 中。

- `error`

### `/test/` 下的API  【已更新】

定义在 `src/main/java/icu/shishc/controller/MyTestController.java` 中。

- `GET /test/returnString` 	返回一个字符串

- `GET /test/testString(s: string)`     接收一个字符串

- `GET /test/testBlog`     返回一个blog

- `GET /test/test404`     返回一个JSON(404， "hello404");


### `/blog/` 下的API  【已更新】

定义在 `src/main/java/icu/shishc/controller/BlogController.java` 中。

- ``GET /blog/square``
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

  

- `GET /blog/u/{userId}`
  获取某一用户的博客列表

  | name         | description |
  | ------------ | ----------- |
  | page: int    | default = 1 |
  | size: int    | default = 5 |
  | userId: int | 用户ID      |

- `GET /blog/{title}`
  通过标题查找博客

  | name          | dscp     |
  | ------------- | -------- |
  | title: string | 博客标题 |

- `GET /blog/u/{userId}/{status}`
  获取某一用户的某种状态的博客

  | name         | dscp                                 |
  | ------------ | ------------------------------------ |
  | page: int    | default = 1                          |
  | size: int    | default = 5                          |
  | userId: long | 用户ID                               |
  | status: int  | 0: PUBLIC,  1:PRIVATE,  ELSE:ILLEGAL |

- `GET /blog/u/{userId}/{bid}/previous`
  获取某用户某篇博客的上一篇博客

  | name   | dscp   |
  | ------ | ------ |
  | bid    | 博客ID |
  | userId | 用户ID |

- `GET /blog/u/{userId}/{bid}/next`
  获取某用户某篇博客的下一篇博客

  | name         | dscp   |
  | ------------ | ------ |
  | bid: long    | 博客ID |
  | userId: long | 用户ID |

- `POST /blog/add`
  发布一篇博客

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | userId: long    | 博客所属的用户ID                |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |

- `POST /blog/update`
  更新一篇博客

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | bid: long       | 要修改的博客id                  |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |

- `GET /blog/delete`
  删除一篇博客

  | name | dscp           |
  | ---- | -------------- |
  | bid  | 要删除的博客id |

### `/user/` 下的API

定义在 `src/main/java/icu/shishc/controller/UserController.java` 中。

- `GET get/by-username(username: string)`

- `update/user{userId: number, username: string, password: string, age: number, gender: string, hobby: string, email: string}`

- `delete/user(uid: number)`

### `/comment/` 下的API

定义在 `src/main/java/icu/shishc/controller/CommentController.java` 中。

- `GET get/message`

- `GET get/by-id(bid: number)`

- `POST add{blogId: number, username: string, email: string, content: string, parentCommentId: number}`