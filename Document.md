# 团队协作与管理平台的 Document

## 目前已有大致功能

- 在线聊天
- 工作台
- 云文档



## 具体实现

### 聊天好友及群组聊天的表设计

<img alt="技术栈" src="https://raw.githubusercontent.com/Zeekg-zk/Collaborative-Platform/master/doc/wiki/chat_sql_struct.png" />

约定：两个人的群组就是单对单聊天（私聊），三人及以上就是群组聊天了。

成为好友之前需要发送邀请（根据 email 发送），若对方同意，则建立起一个两人群组，也就是私聊。

若用户 A 想要建立群聊，则 A 还需要另外两个用户，这两个用户也得是好友，也就是说建立群聊时只能邀请已经是好友的用户。

`chatroom`表中有`id`、`userIds`、`name`这三个属性，可以理解成群组 id、在这个群组的用户 id 和 这个群组的名称（若是两人的话，name 默认为空字符串）。

`chat_line`表中拥有发送时间、chatroom 的 id，发送此信息的用户的 id 与 姓名、发送的信息、发送信息的类型。

