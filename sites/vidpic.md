---
site_id: "vidpic"
name: "VidPic"
production_url: "https://vidpic.io/"
changelog_url: "https://vidpic.io/changelog/"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-28"
---

# VidPic 当前待办事项

## 已批准任务

### 25. 在公开更新日志补录已交付的重要功能

- 优先级：`P2`
- 页面或界面：`/changelog/`。
- 当前问题与线上证据：预览站更新日志仍显示“There are no entries yet.”，用户无法在此查看此前的重要更新。
- 修改要求：按以下日期倒序发布五条英文记录。日期采用对应任务首次推送的日期。同一天的记录共用日期标题，每条保留独立标题和正文。

  **December 27, 2026**

  **Switch languages without leaving your tool**
  Use the language links in the footer to open the same tool in another language. For example, switching from German to English on Face Swap keeps you on Face Swap.

  **December 26, 2026**

  **Use up to three reference images in one video**
  Add one image and describe the motion, or combine up to three images in a single clip. Use tags to tell VidPic what to take from each one. For example: “Place the bicycle from @img1 on the street in @img2.” Open Guide beside the prompt for more examples.

  **Bring a character into your next film**
  Save a character to your AI Film library. When you start another film, choose that character from your library to use the same reference again.

  **December 25, 2026**

  **Preview the motion before generating in HD**
  In Image to Video, generate a preview and play it back to check the motion. Adjust the prompt if you want a different result, or continue to Generate HD Video when you’re ready.

  **Sign in with an email code**
  Enter your email, then type the code on the next screen to sign in or create an account. The code screen shows where the email was sent. You can change the address there or request another code when the countdown ends.

- 验收标准：页面按上述三个日期展示五条更新，日期、标题和正文完整；桌面和手机均可阅读。移除空状态提示。发布前核对角色库可从一部影片保存角色并在另一部影片中选用。
- 不要修改：已有历史条目、功能行为和计费规则。

### 35. 确保参考图增删后图位和计数同步

- 优先级：`P2`
- 页面或界面：首页 Image to Video AI 的三个参考图位，登录状态。
- 当前问题与线上证据：桌面和手机宽度下均已显示“Add images”和两个“Optional”图位。匿名点击上传会触发注册提示，登录后的增删状态尚未实测。
- 修改要求：用已登录会话核对三个图位的选图、拖入、移除和计数联动，修正与以下验收标准不符的行为。
- 验收标准：点击任一空位均可添加图片，桌面支持一次拖入多张。添加一张后可继续生成；添加两张后显示两张缩略图、一个空位及“2 of 3”；满三张时无添加入口；移除任一张后重新显示可添加的空位，计数同步减少。桌面和移动端均可操作移除按钮。
- 不要修改：三张上限、支持的文件格式、登录规则、提示词引用和生成计费逻辑。

### 42. 移动端账号按钮只显示头像，桌面端保持宽度稳定

- 优先级：`P2`
- 页面或界面：登录后各页面顶部导航右侧的账号按钮。
- 当前问题与线上证据：用户反馈账号按钮宽度时常变化。移动端截图中，头像旁仍有积分图标、余额和下拉箭头，较长余额的展示空间有限。
- 修改要求：沿用现有移动导航断点，将移动端账号按钮收为单个可点击的头像。移除按钮内邮箱、积分图标、余额和下拉箭头的显示及占位。为按钮提供本地化的无障碍名称，点击头像打开现有账号菜单。桌面端为账号按钮预留稳定宽度，固定头像和箭头位置，长邮箱单行省略，加载和积分更新时保持相同占位。
- 验收标准：在移动导航下，余额为 0 或多位数时都只看到头像，点击可打开账号菜单。桌面端保持同一视口宽度，切换功能页、刷新、更新余额或开合菜单时，按钮边界及箭头位置稳定。
- 不要修改：账号菜单内容、邮箱数据、积分计算和登录流程。

### 43. 让窄屏页脚的长菜单名在列内完整显示

- 优先级：`P3`
- 页面或界面：使用公共功能页页脚的移动页面，德语 AI Film 页可复现。
- 当前问题与线上证据：在 320 CSS 像素宽的视口中，页脚“Änderungsprotokoll”链接的可用宽度为 110 像素，内容宽度为 126 像素，文字超出所在列。
- 修改要求：允许页脚菜单链接在列内换行；单个词超过整列宽度时允许词内折行，链接点击区域随文字高度增长。
- 验收标准：320 像素宽时完整显示“Änderungsprotokoll”，文字和点击区域均在本列内；390 像素宽时，能单行放下的链接继续单行显示。
- 不要修改：翻译文本、链接目标和菜单顺序。

### 44. 扩大手机注册弹窗内登录链接的触摸区域

- 优先级：`P3`
- 页面或界面：注册奖励弹窗进入邮箱注册步骤后的“Already have an account? Sign in”。
- 当前问题与线上证据：在 320 像素宽的手机视口，邮箱注册弹窗中“Sign in”的实际按钮高度只有 20 像素，点在文字上方或下方容易落在按钮外。
- 修改要求：在移动端为“Sign in”按钮提供至少 44 × 44 CSS 像素的触摸区域，保持它与账号提示文字的阅读顺序，并与发送验证码按钮的点击区域分开。
- 验收标准：在 320 和 390 像素宽的视口中，点击“Sign in”文字及其上下内边距都进入邮箱登录步骤，且不会触发验证码发送或造成横向滚动。
- 不要修改：登录注册文案、奖励资格和验证码流程。
