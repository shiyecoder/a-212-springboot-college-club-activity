# 基于SpringBoot+Vue的高校社团活动管理平台设计与实现

**项目编号** `A-212`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-212，基于SpringBoot+Vue的高校社团活动管理平台设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向高校的社团活动管理平台，旨在为高校社团提供全方位的信息化管理服务。系统涵盖社团管理、活动管理、成员管理、费用管理、公告管理等核心功能，支持多角色权限控制，实现社团活动的高效管理与运营。

为管理员提供活动、用户、会员、角色、Club、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- 新增角色（角色名称、角色标识、角色描述）。

#### 核心功能

高校社团活动管理平台设计与实现。

拥有最高权限，负责系统全局管理。

普通学生，可浏览社团信息并申请加入。

**用户管理**

- 新增用户（用户名、密码、姓名、手机号、邮箱、性别、头像、角色）。
- **搜索条件**　用户名、姓名、角色（下拉框）。

**菜单管理**

- 新增菜单（菜单名称、路由路径、组件路径、图标、排序、父级菜单、菜单类型）。
- **注意**　在菜单管理和分配菜单中隐藏"菜单管理"选项。

**社团信息管理**

- 新增社团申请（社团名称、社团类型、社团简介、社团Logo、社团负责人）。
- **社团审批（系统管理员**　通过/驳回）。
- **搜索条件**　社团名称、社团类型（下拉框）、状态（下拉框）。

成员角色设置（普通成员/社团管理员）。

**活动管理**

- 发布活动（活动名称、活动类型、活动海报（图片上传）、活动时间、活动地点、报名截止时间、报名人数限制、活动描述）。
- 活动状态管理（未开始/报名中/进行中/已结束）。
- **搜索条件**　活动名称、活动类型（下拉框）、活动状态（下拉框）、所属社团（下拉框）。

- **搜索条件**　活动名称、审核状态（下拉框）。

**公告管理**

- 发布公告（公告标题、公告内容、公告类型、所属社团）。
- **搜索条件**　公告标题、公告类型（下拉框）。

**社团费用管理**

- 新增费用记录（费用类型（收入/支出）、金额、费用说明、所属社团）。
- **搜索条件**　费用类型（下拉框）、所属社团（下拉框）。

提交建议（建议内容、所属社团）。

**个人信息管理**

修改个人信息（姓名、手机号、邮箱、性别）。上传头像（上传后右上角同步显示）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　社团ID / 用户ID / 用户姓名 / 成员角色：0-普通成员 1-社团管理员 / 状态：0-待审核 1-已通过 2-已驳回 / 加入时间 / 更新时间。

- **展示列**　活动名称 / 活动类型 / 所属社团ID / 所属社团名称 / 活动海报 / 活动开始时间 / 活动结束时间 / 活动地点。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-212/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-212」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
