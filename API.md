待补全。

### `/` 下的API【已更新】【权限已更新】

定义在 `src/main/java/icu/shishc/controller/LoginController.java` 中。

- `POST login`

  > 权限级别：anon所有人

  用户登录  loginDTO： username(String),  password(String)。如果要登录用户已经注销，则不能进行登录。

  | name     | dscp     |
  | -------- | -------- |
  | loginDTO | 登录参数 |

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

  注册用户  参数User user 【下方表格是必填的字段】
  
  | name               | dscp                                                         |
  | ------------------ | ------------------------------------------------------------ |
  | username: String   | 用户名                                                       |
  | pwd: String        | 密码                                                         |
  | userIdentity: Enum | 用户身份【默认是blogger】【BLOGGER：0， ADMIN：1】【不必填】 |
  | email: String      | 邮箱                                                         |

### `/blogs/` 下的API  【已更新】【权限已更新】

定义在 `src/main/java/icu/shishc/controller/BlogController.java` 中。

- ``GET /blogs/square``
  
  > 权限级别：anon
  
  获取博客广场
  
  | name      | description            |
  | --------- | ---------------------- |
  | page: int | 分页页码，default = 1  |
  | size: int | 分页大小，default = 10 |
  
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
  
- `GET /blogs/u/blog`
  
  > 权限级别：anon
  
  获取某一用户的博客列表
  
  | name         | description |
  | ------------ | ----------- |
  | page: int    | default = 1 |
  | size: int    | default = 10 |
  | userId: long | 用户ID      |
  
- `GET /blogs/title`
  
  > 权限级别：anon
  
  通过标题查找博客
  
  | name          | dscp     |
  | ------------- | -------- |
  | title: string | 博客标题 |
  
- `GET /blogs/id`
  
  > 权限级别：anon
  
  通过id查找博客
  
  | name      | dscp   |
  | --------- | ------ |
  | bid: long | 博客id |
  
- `GET /blogs/u/id/previous`
  
  > 权限级别：anon
  
  获取某用户某篇博客的上一篇博客
  
  | name   | dscp   |
  | ------ | ------ |
  | bid    | 博客ID |
  | userId | 用户ID |
  
- `GET /blogs/u/id/next`
  
  > 权限级别：anon
  
  获取某用户某篇博客的下一篇博客
  
  | name         | dscp   |
  | ------------ | ------ |
  | bid: long    | 博客ID |
  | userId: long | 用户ID |
  
- `POST /blogs/blog`
  
  > 权限级别：authc[认证级别]
  >
  > 这个接口的参数是一个实体Blog，下面是字段具体含义
  
  发布一篇博客
  
  | name            | dscp             |
  | --------------- | ---------------- |
  | userId: long    | 博客所属的用户ID |
  | title: String   | 博客标题         |
  | content: String | 博客内容         |
  
- `POST /blogs/blog`
  更新一篇博客

  > 这个接口的参数是一个实体Blog，下面是字段具体含义

  | name            | dscp                                 |
  | --------------- | ------------------------------------ |
  | bid: long       | 要修改的博客id                       |
  | title: String   | 博客标题                             |
  | currentUserid   | 当前用户id，必须与博客所属用户id一致 |
  | content: String | 博客内容                             |
  
- `GET /blogs/blog`
  删除一篇博客

  | name          | dscp                                 |
  | ------------- | ------------------------------------ |
  | bid           | 要删除的博客id                       |
  | currentUserid | 当前用户id，必须与博客所属用户id一致 |

### `/users/` 下的API【已更新】【权限已更新】

定义在 `src/main/java/icu/shishc/controller/UserController.java` 中。

- `GET /users/username`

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
  | usersite: String | 修改后的个人网页                               |
  | avatar           | 修改后的头像                                   |
  | email: String    | 修改后的邮箱                                   |
  
- `DELETE /users/user`

  删除用户【删除一个用户，会删除用户的所有数据同时更新所有与这个用户有关的表和字段】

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

### `/attentions/`下的API【已更新】(用户间的关注)【权限已更新】

定义在`src/main/java/icu/shishc/controller/AttentionController.java`中。

- `POST /attentions/attention`

  新增一个关注

  > 权限级别：authc

  | name         | dscp     |
  | ------------ | -------- |
  | uid : long   | 关注者id |
  | uided : long | 被关注id |

- `DELETE /attentions/attention`

  取消一个关注

  > 权限级别：authc

  | name  | dscp       |
  | ----- | ---------- |
  | uid   | 关注者id   |
  | uided | 被取关的id |

- `GET /attentions/attention`

  是否关注

  > 权限级别：authc

  | name         | dscp     |
  | ------------ | -------- |
  | uid : long   | 关注者id |
  | uided : long | 被关注id |

- `GET /attentions/u/attention`

  获取他的关注

  > 权限级别：authc

  | name       | dscp                |
  | ---------- | ------------------- |
  | page : int | 第几页 default = 1  |
  | size : int | 页大小 default = 20 |
  | uid : long | 当前用户id          |

- `GET /attentions/u/attentioned`

  获取他的粉丝

  | name       | dscp                |
  | ---------- | ------------------- |
  | page : int | 第几页 default = 1  |
  | size : int | 页大小 default = 20 |
  | uid : long | 当前用户id          |

### `/collections/`下的API【已更新】(用户的收藏夹)【权限已更新】

- `GET /collections/collection`

  判断用户是否已经收藏了该博客

  | name | dscp   |
  | ---- | ------ |
  | uid  | 用户id |
  | bid  | 博客id |

- `POST /collections/collection`

  新增一个收藏

  > 权限等级：authc

  | name | dscp           |
  | ---- | -------------- |
  | uid  | 用户id         |
  | bid  | 被收藏的博客id |

- `DELETE /collections/collection`

  删除一个收藏

  > 权限等级：authc

  | name | dscp   |
  | ---- | ------ |
  | uid  | 用户id |
  | bid  | 博客id |

- `GET /collections/u`

  获取用户的收藏夹

  > 权限等级：authc

  | name | dscp   |
  | ---- | ------ |
  | page | 当前页 |
  | size | 页大小 |
  | uid  | 用户id |

### `/comments/` 下的API【已更新】【权限已更新】

定义在 `src/main/java/icu/shishc/controller/CommentController.java` 中。

- `GET /comments/b`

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

### /likes/下的API【已更新】【权限已更新】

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

- `GET /likes/like`

  > 权限级别：blogger

  是否点赞

  | name      | dscp   |
  | --------- | ------ |
  | bid: Long | 博客id |
  | uid: Long | 用户id |