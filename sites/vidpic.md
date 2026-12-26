---
site_id: "vidpic"
name: "VidPic"
production_url: "https://vidpic.io/"
changelog_url: "https://vidpic.io/changelog/"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-26"
---

# VidPic 当前待办事项

## 已批准任务

### 25. 在公开更新日志记录本批次实际发布的重要功能

- 优先级：`P2`
- 页面或界面：`/changelog/`。
- 当前问题与线上证据：预览站 /changelog/ 正文显示“There are no entries yet.”，目前没有本批次条目。
- 修改要求：待多参考图和角色库相应能力实际发布，按本批次实际发布日期合写一条记录。仅描述已可用的功能：多图上限、单图自动使用及 @img1 等引用，或将已保存的角色带入另一部影片。
- 验收标准：本批次只有一条带日期的记录，描述与已发布功能一致；尚未发布的能力不出现在日志中。
- 不要修改：历史条目及日期，不写内部实现或常规文案调整。

### 33. 移除文生视频表单的音频开关

- 优先级：`P2`
- 页面或界面：[预览站文生视频](http://155.138.214.216:8094/text-to-video/)及各语言版本，桌面和移动端的生成表单。
- 当前问题与线上证据：用户截图中，生成按钮上方单独显示“Audio”标签、切换开关和“Off”状态文字。
- 修改要求：移除整组音频控件及其专属间距，让生成按钮紧接上一组参数。提交生成时沿用该工具现有的默认音频设置。
- 验收标准：匿名和登录状态下，页面均无音频标签、开关、状态文字或空白行，键盘焦点不会停在原开关位置。相同参数下，按钮报价与移除前使用默认音频设置时一致，仍可正常提交生成。
- 不要修改：时长、分辨率、其他生成参数、计费规则及其他工具的音频设置。

### 34. 在 FAQ 说明免费注册积分每人限领一次

- 优先级：`P2`
- 页面或界面：[预览站 FAQ](http://155.138.214.216:8094/faq/)及其各语言版本，注册与积分相关问答。
- 当前问题与线上证据：用户要求在公开 FAQ 说明免费注册积分的领取次数，以及同一人注册多个账户时适用的规则。
- 修改要求：在注册与积分相关问答旁增加一组问答。英文问题使用“Can I get free sign-up credits more than once?”，答案使用“No. Eligible users can receive free sign-up credits only once per person, even if they create multiple accounts.” 各语言保留“符合资格”“每人一次”和“多个账户仍只算一次”三层含义。
- 验收标准：各语言 FAQ 均能找到这组问答；答案明确领取次数按用户计算，不作无条件赠送承诺。若页面已有 FAQ 结构化数据，确保对应问答与可见文案一致。
- 不要修改：赠送资格、积分额度、领取逻辑和其他 FAQ 答案。
