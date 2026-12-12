---
name: aiqa-data-workbench
description: 为大聪明Agent学习工作台创建真实数据库和后端数据服务。用户要求将index.html接入数据库、设计集合或数据表、实现动态题库/试卷/错题/学习计划管理时使用。适用于微信云开发、CloudBase、MongoDB、PostgreSQL 或 Supabase。
---

# 大聪明Agent 数据工作台建设

## 目标

读取 `index.html` 和原小程序 `../AIQAMng/miniprogram` 的数据结构，在目标数据库中创建真实的数据表、索引、关联关系和后端 API，然后将工作台的 localStorage 数据适配层替换为远程 API。

不要只创建静态页面或输出伪 SQL。具备数据库权限时，应实际执行建表、索引、安全规则和验证查询；权限不足时，明确列出需要管理员执行的步骤。

## 必须创建的数据集合

所有集合使用 `_id` 作为主键。SQL 数据库可使用 `TEXT PRIMARY KEY`；JSON 数组和对象字段使用 `JSONB`。时间统一使用毫秒时间戳 `BIGINT`。

### 1. `aiqa_category` 分类

必需字段：

- `_id`: 分类 ID。
- `name`: 分类名称，必填且在同一租户内唯一。
- `status`: `1` 发布、`0` 草稿。
- `statusName`: 状态文案。
- `sortNum`: 排序数字，默认 `0`。
- `recommend`: 推荐权重，默认 `0`。
- `icon`: 图标地址，可空。
- `devid`: 租户或设备标识，可空。
- `time`、`createTime`: 创建和排序时间。
- `_openid`: 创建人。

索引：`(status, sortNum)`、租户场景下的 `(devid, status, sortNum)`。

### 2. `aiqa_tag` 标签

必需字段：`_id`、`name`、`icon`、`status`、`sortNum`、`devid`、`time`、`_openid`。

索引：`(status, sortNum)`；标签名称按租户唯一。

### 3. `aiqa_question` 题目

必需字段：

- `_id`: 题目 ID。
- `title`: 题干，必填。
- `qaContent`: 富文本补充内容。
- `qaImg`、`qaCode`: 图片和代码。
- `ansdesc`: 解析或主观题参考答案。
- `type`: `1` 单选、`2` 主观、`3` 多选。
- `typeName`: 题型文案。
- `answers`: 选项数组，元素结构为 `{name, value, ck}`；`ck=1` 表示正确答案。
- `subCategory`: 分类 ID，关联 `aiqa_category._id`。
- `subCategoryName`: 分类冗余名称，便于列表展示。
- `level`、`levelName`: 难度。
- `tags`: 标签 ID 数组。
- `status`、`statusName`。
- `recommend`、`vip`、`score`、`read`、`like`、`sortNum`。
- `froms`: 来源，例如手动添加、AI生成、文件导入。
- `time`、`createTime`。
- `_openid`: 创建人。
- `z_update_openid`: 最近修改人。

约束：

- 单选和多选至少两个有效选项。
- 单选必须且只能有一个 `ck=1`；多选至少一个 `ck=1`。
- 主观题 `answers=[]`，参考答案写入 `ansdesc`。
- `subCategoryName` 应通过后端关联分类补齐，不信任前端传值。

索引：`(status, time DESC)`、`(subCategory, status, time DESC)`、`(_openid, time DESC)`。搜索场景增加题干全文索引。

### 4. `aiqa_exam` 试卷

必需字段：

- `_id`: 试卷 ID。
- `title`、`desc`、`content`、`img`。
- `qas`: 题目 ID 数组，关联 `aiqa_question._id`，顺序就是出题顺序。
- `category`、`categoryName`。
- `subCategory`、`subCategoryName`。
- `tags`: 标签 ID 数组。
- `status`、`statusName`、`recommend`、`vip`、`scoreFlag`。
- `read`、`like`、`time`、`createTime`。
- `_openid`、`z_update_openid`。

索引：`(status, time DESC)`、`(category, status, time DESC)`。

约束：`qas` 不得包含不存在的题目。删除题目时，应从相关试卷的 `qas` 中移除或禁止删除。

### 5. `aiqa_user` 用户

必需字段：`_id`、`_openid`、`nickname`、`avatar`、`student`、`vip`、`status`、`time`、`createTime`。

约束与索引：`_openid` 唯一。匿名登录采用“按 OpenID 查询，不存在则创建”的方式，避免重复档案。

### 6. `aiqa_user_exam` 测评记录

必需字段：

- `_id`、`_openid`、`userid`。
- `aid`: 试卷 ID，关联 `aiqa_exam._id`。
- `title`、`subCategory`、`qas`。
- `nickname`、`rightCount`、`totalCount`、`totalScore`。
- `ansUcks`: 用户答案对象，格式 `{题目ID: "A , B"}`。
- `wrongText`、`time`、`delFlag`。

索引：`(_openid, aid, delFlag)`、`(aid, time DESC)`、`(userid, time DESC)`。

首次交卷存档；重复交卷返回 `existFlag=1`，不要覆盖第一次成绩。

### 7. `aiqa_user_wrong_qa` 错题

必需字段：`_id`、`_openid`、`qid`、`qans`、`nickname`、`userid`、`student`、`time`。

约束与索引：

- `qid` 关联 `aiqa_question._id`。
- 对 `(_openid, qid)` 建唯一索引。
- 新错题执行 upsert；再次答错更新 `qans` 和 `time`，不要插入重复记录。
- 查询时先按 `_openid` 获取错题，再批量关联题目，按 `time DESC` 排序。

### 8. `aiqa_favorite` 收藏

必需字段：`_id`、`_openid`、`fid`、`cid`、`title`、`type`、`time`。

`fid` 关联题目 ID；对 `(_openid, fid)` 建唯一索引。

### 9. `aiqa_config` 管理员配置

必需字段：`_id`、`openid`、`name`、`role`、`status`、`time`。

管理员配置与普通用户分开存储。不要让前端直接声明管理员身份，后端每次执行管理操作前都验证 `openid + role + status`。

## 需要实现的后端操作

优先复用现有页面调用名称，也可以封装成 REST API：

- 分类和标签：列表、新增、编辑、上下架、排序。
- 题目：分页列表、搜索、分类/标签/题型筛选、新增、编辑、删除。
- 试卷：列表、新增、编辑、删除、按 ID 获取试卷及其题目。
- 匿名登录：OpenID 查询或创建用户。
- 保存题目并组卷：保存所选题目，取得 ID 数组，再创建试卷 `qas`。
- 交卷：校验答案、计算成绩、保存 `aiqa_user_exam`、upsert 错题。
- 错题：查询、重新作答、删除；重新答错仍执行 upsert。
- 收藏：新增、取消、查询。
- 学习计划：列表、新增、修改完成状态、删除、清除已完成。

“保存题目并组卷”和“交卷 + 保存成绩 + 写入错题”必须使用事务。任一步失败时回滚，避免只保存一半数据。

## 学习计划周期规则

保留字段：`repeat`、`done`、`completedPeriod`。

- `none`: 不重置。
- `daily`: 使用本地日期 `YYYY-MM-DD`，新一天重置。
- `weekly`: 使用周一作为一周开始，新一周重置。
- `monthly`: 使用 `YYYY-MM`，新月份重置。

周期任务仅在 `completedPeriod` 等于当前周期时视为完成。跨周期读取时返回 `done=false`，不要删除历史完成记录。

## 安全要求

- 普通用户只能读取、修改自己 `_openid` 的错题、收藏、测评记录和学习计划。
- 公开题目和试卷只允许读取 `status=1` 的内容。
- 新增、编辑和删除管理数据必须验证管理员权限。
- 后端验证所有题干、选项、正确答案、分类和关联 ID，不信任前端提交。
- 删除优先使用逻辑删除或保留历史记录所需的关联数据。
- DeepSeek Key 只能放在服务端环境变量中，不得写入 HTML、日志或返回给前端。
- 浏览器直连 DeepSeek 只用于本地调试；生产环境使用服务端代理并增加鉴权、限流和超时控制。

## 替换 HTML 数据适配层

当前 `index.html` 使用：

- `STORAGE_KEY` 对应的 `loadDB()`：加载全部数据。
- `persist()`：持久化全部数据。
- `settings()`：读取 AI 配置。

接入数据库时：

1. 保留现有字段名称 `_id`、`qas`、`ansUcks` 等，减少前端改动。
2. 将 `loadDB()` 改为启动时调用分类、题目、试卷、错题和计划 API。
3. 不要在每次 `persist()` 时覆盖整张表；将各操作拆成对应的创建、更新和删除请求。
4. 写操作成功后更新本地 `db` 并重新渲染；失败时提示用户，必要时回滚内存状态。
5. AI 请求从浏览器 `callAI()` 转移到服务端代理，前端只传主题、图片或文件，不传 API Key。
6. 将设置中的“本地数据模式”改为“云端数据模式”，并增加加载、错误和重试状态。

## 验证与交付

完成后必须验证：

1. 所有集合、唯一索引和查询索引真实存在。
2. 单选/多选正确答案约束生效。
3. 题目分类和试卷题目关联有效。
4. 同一 OpenID 匿名登录不会产生重复用户。
5. 保存题目后，返回的题目 ID 与试卷 `qas` 完全一致。
6. 交卷事务能同时保存成绩和错题，失败会回滚。
7. 错题 upsert 不产生重复记录，且用户不能读取他人的错题。
8. 日、周、月计划在跨周期后正确重置。
9. 导出或查询的数据能驱动 `index.html` 的列表、统计和筛选。
10. 数据库中不出现 API Key，前端源码中也不包含生产密钥。

交付时说明：创建的数据库对象、执行过的迁移、后端路由、前端适配层修改、验证结果，以及仍需管理员完成的权限或环境配置。
