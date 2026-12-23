---
site_id: "vidou"
name: "Vidou"
production_url: "https://vidou.ai/"
changelog_url: "not_established"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-23"
---

# Vidou 当前待办事项

## 已批准任务

### 发布博客文章 25 Cinematic Image to Video Prompts

- 优先级：P1
- 页面或界面：`https://vidou.ai/blog/cinematic-image-to-video-prompts/`、Blog 列表、XML Sitemap 和下列两篇旧文。
- 当前问题与线上证据：新文地址返回 404。现有提示词指南、自然动作范例和运镜文章分别讲写法、动作和镜头选择，本篇提供按叙事目的分组的 25 个电影感镜头提示词，演示同一场景的横竖构图和跨镜头剪辑。
- 修改要求：
  1. 以下英文标题、元数据、正文、25 段提示词、图注、披露、链接、按钮和回链均为发布定稿。沿用英文 Blog 模板和面包屑，逐字集成。若事实与线上冲突或素材缺失、损坏、规格不符，停止并退回，不自行改稿、生成或替换素材。
  2. Slug 为 `cinematic-image-to-video-prompts`，Canonical 为 `https://vidou.ai/blog/cinematic-image-to-video-prompts/`。Title 为 `25 Cinematic Image to Video Prompts for Storytelling | Vidou`。Meta Description 与卡片摘要为 `Try 25 cinematic Image to Video prompts for suspense, reveals, subtle gestures, changing light and match cuts. Each includes a tip for choosing a source photo.`。H1 仅渲染定稿首行一次。分类 `Guide`，阅读时长 `9 min read`。显示 `By Vidou`，作者链接到 `https://vidou.ai/about/`。
  3. Open Graph 设置 og:type 为 article、og:title 同 H1、og:description 同 Meta Description、og:url 同 Canonical、og:image 为 `https://vidou.ai/images/blog/cinematic-station.jpg`，宽高 1536×864，alt 同封面。Twitter Card 使用 summary_large_image，title、description、image、image:alt 同 OG。输出一份 BlogPosting，headline、description、image、mainEntityOfPage 对应 H1、Meta Description、封面绝对 URL、Canonical。author 和 publisher 均为名称 Vidou、url 为上述 About 地址的 Organization。将新文加入列表及 Sitemap。可见日期、列表日期、time、datePublished、dateModified、分享日期及 Sitemap lastmod 使用实际首次公开日期，机器字段使用 ISO 格式。
  4. 将 `assets/vidou-blog/cinematic-image-to-video-prompts/` 下四张 JPEG 原样发布到 `https://vidou.ai/images/blog/`，文件名不变。每组依次为 1536×864 和 768×432，声明 width、height、1536w 和 768w 的 srcset，sizes 沿用现有模板。
     - 封面 `cinematic-station.jpg` 和 `cinematic-station-768w.jpg` 放在 H1 后、首段前，展示前两个提示词的旅客和轨道弯道。优先加载，兼作列表和分享图。Alt 为 `A traveler in a yellow raincoat watches empty tracks curve along a misty coast at dusk`。
     - 正文图 `cinematic-match.jpg` 和 `cinematic-match-768w.jpg` 放在定稿标记处，演示第 21 和 22 条的形状匹配剪辑，保留完整双联画，延迟加载，alt 和图注照录。
  5. 各提示词使用独立引用块，保留编号和选图说明。正文唯一工具锚文本为 `advanced Image to Video workspace`，末尾 `Create a Cinematic Shot` 渲染成独立按钮，均链接至 `https://vidou.ai/image-to-video/`。中段加粗提示及图片不加链接。
  6. 新文可访问后，在以下两篇旧文指定小节末各添加一句，保留原发布日期及已有链接，不因增加回链刷新日期。
     - `/blog/image-to-video-prompt-guide/` 的 `A Reusable Motion Prompt Template` 末尾添加 `For scenes built around suspense, gestures or a cut between shots, try these [25 cinematic Image to Video prompts](https://vidou.ai/blog/cinematic-image-to-video-prompts/).`
     - `/blog/best-camera-movements-ai-image-to-video/` 的 `1. Static Camera: Best for Stability` 末尾添加 `See how a fixed camera can build suspense in these [cinematic prompts for a railway platform and a quiet hallway](https://vidou.ai/blog/cinematic-image-to-video-prompts/).`

```markdown
# 25 Cinematic Image to Video Prompts

Look at the empty bend in the tracks above. If the traveler turns toward it, we expect a train. If the traveler lowers their head while the lights keep burning, we wonder whether the last one has already gone. Same photograph, different story.

These 25 cinematic Image to Video prompts are grouped by what you want the audience to feel or notice. Each entry starts with a cue for choosing a still. Copy the quoted text, swap in details from your picture and decide where you want the shot to end.

## Choose the frame before the movement

For the station photo, try 16:9 if you want to hold the traveler and the distant curve in the same frame. For a 9:16 version, crop a copy around the traveler and the nearest lamp. Now the bend may be gone. Give the viewer a reason to watch the traveler’s shoulders instead.

In Vidou’s [advanced Image to Video workspace](https://vidou.ai/image-to-video/), sign in, upload your still and select the aspect ratio that fits your composition. If you plan to cut two shots together, choose the same ratio and resolution for both. Review the displayed credit requirement before generating each clip.

The camera directions below go in the prompt. They describe the shot you want, and the result can vary. For a breakdown of how to combine an action with a stopping point, see the [Image to Video prompt guide](https://vidou.ai/blog/image-to-video-prompt-guide/).

## Build anticipation

### 1. The train around the bend

Use a wide view with a person on one side and an empty stretch of track on the other.

> Hold the camera under the canopy. The traveler lifts their chin slightly toward the curve and waits. Keep the rails empty and the platform lamps steady. Linger on the bend for one quiet beat.

### 2. The last departure

Try the vertical crop of the same station. Keep the hood and backpack straps visible.

> Frame the traveler from behind. Their shoulders sink slowly as they breathe out. The backpack settles with them. Hold the frame still as a few drops slip from the edge of the hood.

### 3. Someone in the hall

Choose a closed door with a thin strip of light underneath. Keep the floor in view.

> From floor level, watch a shadow cross the strip of light from left to right. It stops halfway across the doorway. The handle stays perfectly still. Hold on the interrupted line of light.

### 4. A signal at sea

Find a distant lighthouse with a visible beam and enough dark water to show its reflection.

> A narrow beam sweeps slowly across the mist. Its reflection briefly catches a patch of water near the camera and slips away. Keep the lighthouse fixed against the dark headland.

### 5. The unanswered call

Start with a phone resting face down near the edge of a wooden table.

> Keep the camera close to the tabletop. The phone vibrates twice, shifting a fraction toward the edge with each pulse. It comes to rest with all four corners still on the wood.

## Reveal something already in the picture

A reveal can be as small as a shift in focus. If you want to move past a foreground object, check how much of the background is already visible. This guide to [camera movements for Image to Video](https://vidou.ai/blog/best-camera-movements-ai-image-to-video/) explains how to judge the available space.

### 6. A face beyond the rain

Use a window portrait with clear droplets and a recognizable face behind the pane.

> Begin with the rain beads sharp. Let focus travel slowly through the glass to the person’s eyes. The drops soften into small points of light. Hold the gaze and keep the camera still.

### 7. The second cup

Look for two cups at opposite ends of a breakfast table, with one empty chair visible.

> Start on the steaming cup in the foreground. Pan gently across the tabletop toward the untouched second cup. Stop with the empty chair just above its rim. Leave both cups in place.

### 8. The mountain crossing

Pick a ridge with a patch of low cloud partly covering a visible trail.

> Wind carries a thin bank of cloud across the pass. A longer stretch of the pale trail comes into view. Keep the rocky skyline steady and let the cloud thin gradually at the edge.

### 9. A familiar silhouette

Choose a backlit figure partly framed by a loose curtain. Leave the outline of one shoulder visible.

> A breeze draws the curtain away from the figure’s shoulder, briefly exposing the full outline of the coat. The cloth drifts back across the sleeve. Keep the figure motionless throughout.

### 10. The empty auditorium

Use a theater interior with an illuminated stage and rows of seats fading into shadow.

> Ease backward along the center aisle. The nearest seat backs widen into the lower corners of the frame while the pool of stage light stays centered. Stop before the aisle disappears.

**Try a silent edit.** Put the station shot from prompt 1 next to the empty chair in prompt 7. Watch once with the station first, then reverse the order. Which version feels like someone is leaving home, and which feels like someone is coming back?

## Let a small gesture carry the scene

### 11. A letter left unread

Choose a close view of a thumb resting against the sealed flap of an envelope.

> The thumb presses lightly against the flap, bending the paper a little. After a pause the pressure eases and the paper springs back. Keep the seal intact and the envelope on the desk.

### 12. Recognition across a room

Start with a face in three quarter view and a little space beside the eyes.

> The eyes shift toward the open side of the frame. A moment later one corner of the mouth lifts into a faint smile. Keep the head angle and the soft light on the cheek steady.

### 13. The swimmer’s decision

Use a tight shot of bare feet on a pool edge, with both heels visible.

> The swimmer rises slowly onto the balls of both feet. The toes stay planted against the tiles. Pause at the highest point, then let both heels settle back onto the same spots.

### 14. The piano bench

Find a pianist’s hand already resting over the keys. A side view makes the key travel easier to see.

> The index finger lowers a single white key and holds it briefly. The key rises with the finger as the hand relaxes. Keep the neighboring keys level and the wrist almost still.

### 15. An unfinished toast

Pick a glass held just above a table with the fingers and liquid line clearly visible.

> The hand lowers the glass until the base meets the table. One small ripple crosses the surface of the drink and fades. The fingers remain loosely wrapped around the glass as the shot ends.

## Show time passing through light and weather

### 16. Morning in the kitchen

Choose a still with a band of sunlight falling across a tiled wall.

> In a gentle time lapse, the bright rectangle of window light travels across two tiles and reaches the edge of a hanging copper pan. The pan catches a warm gleam. Keep the grout lines straight.

### 17. A storm moving inland

Look for a broad field with a visible boundary between sun and shade.

> Follow the edge of a cloud shadow as it rolls across the field toward the distant barn. The barn roof goes dark last. Keep the camera planted and the horizon level.

### 18. Snow after closing

Use a dark storefront with one overhead light and a shallow dusting of snow.

> Hold a wide view as the snowfall thickens inside the cone of light. The flakes drift diagonally toward the pavement. Keep the shop windows dark and the pool of light the same size.

### 19. The end of the candle

Start with a short candle and a visible wick against a dark background.

> The flame narrows, leans to one side and goes out. A thin thread of smoke rises from the glowing wick. Let the nearby wall fall gently into shadow as the light fades.

### 20. A tide mark

Choose a low angle on a wet beach with a clear line of foam and a single shell.

> The last sheet of water retreats down the sand, leaving a bright reflection around the shell. Tiny bubbles collapse along the foam line. The shell stays half buried in the same spot.

## Design a cut between two shots

![A brass pendulum and a setting sun framed as two circles of similar size and position](/images/blog/cinematic-match.jpg)

*Line up the center of the brass disk with the center of the sun. A straight cut can take the viewer from a clock case to the open sea.*

For prompts 21 and 22, use a separate source image for each shot. Bring both clips into your editor. Pause the first where the pendulum crosses the middle and place the sunset immediately after it. Toggle between the two frames. If your eye jumps sideways, shift the second crop until the circles line up.

### 21. The clock before the cut

Choose a frontal view of a pendulum with its resting position centered in the frame.

> The brass pendulum swings a short distance to the left and returns through center in a smooth arc. A warm highlight slides over the disk. Keep the camera square to the clock case.

### 22. The sun after the cut

Use a long view of a large low sun with a little water visible beneath it.

> Open on the round sun centered above the sea. Hold its position while small waves break up the orange reflection below. Keep the camera still long enough for the horizon to register.

### 23. A passing bus

Find a street photo with the side of a bus already entering from the left.

> The bus continues across the frame at a steady pace. Its blue side panel fills the view for a moment as it passes close to the camera. Keep the camera fixed on the opposite pavement.

### 24. A blue curtain

Pair this with the bus. Cut when the blue panel fills the screen and the fabric covers most of the next shot.

> The blue curtain slides to the right along its rail. A narrow stripe of daylight widens into a view of the window. The fabric gathers at the right edge and settles into folds.

### 25. A glance out of frame

Use a close portrait with space above the eyes. Follow it with a shot of something high up, such as the lighthouse in prompt 4.

> The person glances toward the upper right corner. Their chin follows just a little. Hold their eyes on that point while the camera stays close and the background remains soft.

## Find the frame worth keeping

Play the shot once and pause at the instant you understand what changed. In the hallway, that’s when the shadow stops. At the piano, it might be the moment the key returns. Trim a little closer to that frame, then play the sequence again. If the next shot arrives before you can register the gesture, put a few frames back.

If the action itself looks awkward, simplify it before changing the edit. Start with one of these [realistic motion prompt examples](https://vidou.ai/blog/image-to-video-prompt-examples/) and add back only the movement that tells your story.

*AI assisted with the writing and illustrations. The prompts are creative starting points. The station and the paired images illustrate framing and editing ideas, and show no generated Vidou footage.*

[Create a Cinematic Shot](https://vidou.ai/image-to-video/)
```

- 验收标准：新文返回 200、可索引、Canonical 自指，列表和 Sitemap 各收录一次。核对可见署名、日期、分享字段和结构化数据。桌面与手机无横向溢出，两组配图清晰完整。25 个示例顺序正确且可选中复制，三条相关文章内链和两条旧文回链可达。正文只有一处功能页锚文本，末尾按钮与其均进入高级 Image to Video 页面。
- 不要修改：其他文章、工具页面、首页、既有 URL、公共模板和全站导航。
