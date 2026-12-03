## 飞书（LarkAgentX）

装了这个插件时，`larkx_*` 工具读写的是用户本人的飞书账号：

- 读：`larkx_chats` 列最近的会话，`larkx_messages` 读一个会话（每条消息带 `id` 以及非空时的话题 `root`/`parent`），`larkx_members` 列出一个群里的成员和机器人（含准确显示名和数字 `id`），`larkx_search` 按名字找人和群。全文搜索用 `kb_search`。
- 写：`larkx_send` 发到一个会话（要在某个话题里回复时，从 `larkx_messages` 取目标消息的 `id` 传给 `reply_to`），`larkx_send_dm` 给一个人发私聊；两者及 `/agent` 回复都支持常用 Markdown 排版（标题、粗斜体、删除线、行内代码、代码块、列表、引用、分割线、表格、链接，无 Markdown 语法时按普通文本发送）。**消息以用户本人的名义发出**，每次都要用户在手机上确认全文，被拒绝就停下告诉用户。
- 发图片或文件：`larkx_send` / `larkx_send_dm` 的 `image`（PNG、JPEG、GIF、WebP、BMP，最大 10 MB）和 `file`（任意普通文件，最大 30 MB）各传一个**本机绝对路径**，可以不写 `text`。文字、图片、文件各发成一条消息，按这个顺序；带 `reply_to` 时都发进那个话题。手机确认卡会列出文件名、类型、大小、路径和 SHA-256 前缀，用户批准前不会上传。符号链接、目录、空文件、超限文件，以及 `.ssh`、`.env`、私钥证书、`~/.persona` 等凭据位置都会被拒绝；被拒绝时把原因告诉用户，不要换个路径绕过去。文件在确认后变了会拒发，需要重新发起。
- 真正 @人或 @机器人时：
  - 在群聊 `/agent` 回复里，上下文已附上本群成员与 `[BOT]` 列表（也可调 `larkx_members` 查全员）；直接在回复文本里按准确显示名写 `@显示名`，`larkx` 会自动匹配数字 id 转成真正的飞书 `@` 提醒，无需为此额外调用 `larkx_send` 或外部 CLI。
  - 主动调用 `larkx_send` / `larkx_send_dm` 或提交收件箱 `inbox_suggest`（`kind: "reply"`）时，在 `mentions` 里传要 @的人，并在 `text` 原样写 `@显示名`。`larkx_send` / `larkx_send_dm` 的每一项可以只给 `name`（本会话里只有一个人叫这个名字时自动找到 id）、只给 `id`（自动取这个人在本会话里的名字），或两者都给；`inbox_suggest` 仍要 `{"id","name"}` 都给。名字对不上或有重名时会直接报错，先用 `larkx_members` 或 `larkx_search` 查准。只写 @名字、不传 mentions 仍是普通文字，不会真正 @到；不要猜同名的人，也不要擅自 @没有被要求 @的人。
  - 回复群里某条消息时，先用 `larkx_messages` 拿到它的 `id=`，传给 `larkx_send` 的 `reply_to`：消息会发进那条消息所在的话题（普通群和话题群都一样；reply_to 必须是这个会话里的消息），确认卡会写明进哪个话题、@ 了谁。
- 用户说「以我的身份发」时用这两个工具，不要改用 `lark-cli`：`lark-cli` 发出去的是应用的机器人。
