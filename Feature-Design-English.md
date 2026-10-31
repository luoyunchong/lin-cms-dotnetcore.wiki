**English** | [简体中文](https://github.com/luoyunchong/lin-cms-dotnetcore/wiki/%E5%8A%9F%E8%83%BD%E6%A8%A1%E5%9D%97%E7%9A%84%E8%AE%BE%E8%AE%A1)

## Core authorization module
- User information: email, unique username, nickname, avatar, groups, activation status, phone number, admin status, and profile signature
    - [x] Sign up / sign in
    - [x] Upload avatar
    - [x] Change credential
    - Edit basic user information
    - [x] Configure groups
    - Link third-party accounts / sign in
- Account linking: QQ and GitHub quick sign-in.
- Group information: static groups cannot be deleted and their codes cannot be changed; names can be edited.
    - [x] Create, delete, and edit groups
    - [x] Configure group permissions
- File management
    - [x] Upload local files
    - Qiniu Cloud storage
    - File deduplication and instant upload
- [x] System logs: request method and path, HTTP status, time, user nickname and ID, accessed permission, and log message
    - Record system requests

## CMS administration
- [x] Tag management: name, image, enabled status, ordering, article count, and follower count.
    - [x] Create, delete, and edit tags
    - [x] List and disable tags
- Article management:
   - Review or block articles
- Comment management
   - Approve or block comments in the admin interface
   - Administrators can delete comments
- Dictionary management
   - [x] Manage dictionary categories
   - [x] Dictionary management, such as article types (original, reposted, or translated)

## CMS user-facing features
- Category management: select one category when publishing an article.
    - [x] Create, delete, and edit categories (article count, image, name, order)
    - [x] List categories; users can view and edit only their own categories
- Tags: count articles and followers for each tag
    - [x] Tag list
    - [x] Infinite loading
    - [x] Newest / most popular, with fuzzy name search
    - Tags I follow
- Articles
   - [x] Markdown support; create, delete, and edit your own articles, updating the category article count
   - [x] Infinite scrolling and article filtering by tag
   - [x] Like articles
   - Article detail page
        - [x] Table-of-contents navigation pinned on scroll, plus word count and estimated reading time;
        - [x] Author profile: avatar, nickname, signature, and article count;
        - [x] Display article type: original, reposted, or translated
        - Related articles
        - Recommended articles
- Comments
   -  Comment on articles, with hyperlinks and emoji
   - [x] Delete your own comments
   - [x] Like comments
   - [x] Reply to comments
- Following
   - Follow or unfollow users
   - Follow or unfollow tags

### Profile page
- Display user-created categories
- Latest and most popular articles
- Followed users and tags
- Followers
- Profile details: edit personal information and bind an email address

## More
- Notifications for events such as article likes, article comments, comment likes, and replies.

### Mind map

![image](https://camo.githubusercontent.com/49d4fca8ccfef50fb7a2f3106e6be05c4a82b887/68747470733a2f2f706963322e73757065726265642e636e2f6974656d2f3564643366363838386530653265336565393330663435382e706e67)

### Groups
 There are three types:

 ```
id  name        info
1	Admin	    System administrator
2	CmsAdmin	Content administrator
3	User	    Regular user
 ```

### Audit log
Most tables have the following eight fields to record row changes. `is_deleted` implements soft deletion: deleting a row sets it to true. Entity classes inherit **FullAduitEntity** to obtain these fields; the design follows ABP. FullAduitEntity is generic and uses a long ID by default; `FullAduitEntity<Guid>` changes the primary-key type. The LinUser primary key defaults to long, so **create_user_id**, **delete_user_id**, and **update_user_id** use the same type.
```

id	                bigint
create_user_id  	bigint
create_time	        datetime
is_deleted	        bit
delete_user_id  	bigint
delete_time	        datetime
update_user_id	    bigint
update_time	        datetime


```



## Lin CMS repositories

- Backend API [https://github.com/luoyunchong/lin-cms-dotnetcore](https://github.com/luoyunchong/lin-cms-dotnetcore)
- Admin UI [https://github.com/luoyunchong/lin-cms-vue](https://github.com/luoyunchong/lin-cms-vue)
- Frontend UI[https://github.com/luoyunchong/lin-cms-vvlog](https://github.com/luoyunchong/lin-cms-vvlog)
