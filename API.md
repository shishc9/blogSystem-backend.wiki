待补全。

### `/` 下的API

定义在 `src/main/java/icu/shishc/controller/LoginController.java` 中。

- `login(username: string, pwd: string)`

- `GET index`

- `logout`

- `GET noAuth`

- `register{username: string, password: string, userIdentity: "TOURIST" | "BLOGGER", age: number, gender: string, hobby: string, email: string}`

定义在 `src/main/java/icu/shishc/controller/MyErrorController.java` 中。

- `error`

### `/test/` 下的API

定义在 `src/main/java/icu/shishc/controller/MyTestController.java` 中。

- `GET returnString`

- `GET testString(s: string)`

- `GET testBlog`

- `POST testBody(s: string)`

- `GET test404`

- `GET test-mydto`

### `/blog/` 下的API

定义在 `src/main/java/icu/shishc/controller/BlogController.java` 中。

- ``获取博客广场 GET /blog/square``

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
          ...数据列表
  	}
  }
  ```

  

- `获取某一用户的博客列表 GET /blog/u/{userId}`

  | name         | description |
  | ------------ | ----------- |
  | page: int    | default = 1 |
  | size: int    | default = 5 |
  | userId: long | 用户ID      |

- `通过标题查找博客 GET /blog/{title}`

  | name          | dscp     |
  | ------------- | -------- |
  | title: string | 博客标题 |

- `获取某一用户的某种状态的博客 GET /blog/u/{userId}/{status}`

  | name         | dscp                                 |
  | ------------ | ------------------------------------ |
  | page: int    | default = 1                          |
  | size: int    | default = 5                          |
  | userId: long | 用户ID                               |
  | status: int  | 0: PUBLIC,  1:PRIVATE,  ELSE:ILLEGAL |

- `获取某用户某篇博客的上一篇博客 GET /blog/u/{userId}/{bid}/previous`

  | name   | dscp   |
  | ------ | ------ |
  | bid    | 博客ID |
  | userId | 用户ID |

- `获取某用户某篇博客的下一篇博客 GET /blog/u/{userId}/{bid}/next`

  | name         | dscp   |
  | ------------ | ------ |
  | bid: long    | 博客ID |
  | userId: long | 用户ID |

- `发布一篇博客 POST /blog/add `

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | userId: long    | 博客所属的用户ID                |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |

- `更新一篇博客 POST /blog/update`

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                            |
  | --------------- | ------------------------------- |
  | bid: long       | 要修改的博客id                  |
  | title: String   | 博客标题                        |
  | content: String | 博客内容                        |
  | blogStatus      | 博客状态? "PUBLIC" \| "PRIVATE" |

- `删除一篇博客 GET /blog/delete`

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