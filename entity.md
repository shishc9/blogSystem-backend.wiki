### 实体类和数据返回格式

#### 用户User

```java
public class User implements Serializable {

    private static final long serialVersionUID = 1L;

    /**
     * 用户id
     */
    private Long userId;
    /**
     * 用户邮箱
     */
    private String username;
    /**
     * 用户密码
     */
    private String password;
    /**
     * 用户身份 0：博主 1：管理员
     */
    private UserIdentity userIdentity;
    /**
     * 用户个人网址
     */
    private String userSite;
    /**
     * 用户头像
     */
    private String avatar;
    /**
     * 用户邮箱
     */
    private String email;
    /**
     * 博客发布数量
     */
    private Integer postCount;
    /**
     * 用户收藏的博客数量
     */
    private Integer collectionCount;
    /**
     * 点赞数量
     */
    private Integer likeCount;
    /**
     * 他的关注
     */
    private Integer following;
    /**
     * 关注他的
     */
    private Integer followed;
    /**
     * 标记用户是否被注销
     */
    private Integer isDelete;

    private Date gmtCreate;
    private Date gmtLastLogin;
}
```

#### 博客Blog

```java
public class Blog implements Serializable {

    private static final long serialVersionUID = 1L;

    /**
     * 博客id
     */
    private Long blogId;
    /**
     * 发布者id
     */
    private Long userId;
    /**
     * 标题
     */
    private String title;
    /**
     * 正文
     */
    private String content;
    /**
     * 阅读量
     */
    private Integer readNum;
    /**
     * 点赞数
     */
    private Integer likeNum;
    /**
     * 评论数
     */
    private Integer commentNum;
    /**
     * 收藏数
     */
    private Integer collectionNum;
    /**
     * 标记博客是否已经删除
     */
    private Integer isDelete;

    private Date gmtCreate;
    private Date gmtModified;
}
```

#### 登录LoginDTO

```java
public class LoginDTO {
    private String username;
    private String pwd;
}
```

#### 用户返回格式UserDTO

```java
public class UserDTO {

    Long userId;
    String username;
    UserIdentity userIdentity;
    String userSite;
    String avatar;
    String email;
    Integer postCount;
    Integer collectionCount;
    Integer likeCount;
    Integer following;
    Integer followed;
    Integer isDelete;

    public UserDTO(User user) {
        this.userId = user.getUserId();
        this.username = user.getUsername();
        this.userIdentity = user.getUserIdentity();
        this.userSite = user.getUserSite();
        this.avatar = user.getAvatar();
        this.email = user.getEmail();
        this.postCount = user.getPostCount();
        this.collectionCount = user.getCollectionCount();
        this.likeCount = user.getLikeCount();
        this.following = user.getFollowing();
        this.followed = user.getFollowed();
        this.isDelete = user.getIsDelete();
    }
}
```

