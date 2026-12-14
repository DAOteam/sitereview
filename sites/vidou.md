---
site_id: "vidou"
name: "Vidou"
production_url: "https://vidou.ai/"
changelog_url: "not_established"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-14"
---

# Vidou 当前待办事项

## 已批准任务

### 发布博客文章 Source Image Checklist for AI Video: Resolution, Framing and Subject Space

- 优先级：P1
- 页面或界面：`https://vidou.ai/blog/source-image-checklist-for-ai-video/`、Blog 列表、Sitemap 及下列两篇旧文。
- 当前问题与线上证据：目标页返回 404，Blog 列表和 Sitemap 尚无此文。现有比例指南介绍画幅选择，自然动作指南讲解时序，本篇帮助首次制作视频的读者在上传前按实际裁切范围判断原图是否可用。
- 修改要求：
  1. 以下 SEO、标题、正文、表格、图注、提示词、披露、链接及按钮均为发布定稿，逐字集成。若事实与线上不符或素材缺失、损坏、规格不符，停止并退回，不自行改稿、补图或替换。
  2. Slug 为 `source-image-checklist-for-ai-video`，Canonical 为上述新文绝对地址。Title 为 `Source Image Checklist for AI Video | Framing and Resolution`，Meta Description 和列表摘要为 `Check photo resolution after cropping, leave room for motion and spot hidden edges before making an AI video. See when to recrop, change the action or reshoot.`。H1 使用定稿首行，仅渲染一次。分类 `Guide`，阅读时长 `7 min read`，显示 `By Vidou`，署名链接到 `https://vidou.ai/about/`。
  3. 沿用面包屑。Open Graph 使用 `og:type=article`，`og:title` 同 H1，`og:description` 同 Meta Description，`og:url` 同 Canonical，`og:image` 为 `https://vidou.ai/images/blog/source-image-fox.jpg`，宽高 1536×864，alt 同封面。Twitter Card 为 `summary_large_image`，title、description、image、image:alt 与 OG 对应字段一致。输出一份 `BlogPosting`，headline、description、image、mainEntityOfPage 分别使用 H1、Meta Description、封面绝对 URL、Canonical，author 和 publisher 均为名称 Vidou、url 为上述 About 地址的 Organization。可见日期、列表日期、time、datePublished、dateModified、Sitemap lastmod 对齐实际首发日，机器字段用 ISO 日期。将新文加入列表及 Sitemap。
  4. 将 `assets/vidou-blog/source-image-checklist-for-ai-video/` 的以下 JPEG 原样发布到 `https://vidou.ai/images/blog/` 下，保留文件名。每组分别为 1536×864、768×432，明确 width、height、1536w 与 768w 的 srcset，sizes 沿用同版文章，移动端表格正常换行。
     - 封面 `source-image-fox.jpg`、`source-image-fox-768w.jpg` 放在署名日期后、首段前，展示狐狸前方的运动空间，完整显示尾尖，优先加载，同步用于列表和分享。Alt 为 `Red fox facing right with open snow ahead and its tail near the left edge`。
     - 正文图 `source-image-mug.jpg`、`source-image-mug-768w.jpg` 仅在定稿图片位置延迟加载，展示杯柄内缘与杯底接触线，alt 和图注照录。
  5. 正文仅 `free Image to Video generator` 一个工具锚文本。文末 `Animate Your Photo` 渲染为按钮，两者都指向首页 `https://vidou.ai/#image-to-video`，适用于首次上传。中段加粗提示保留纯文本，图片不加链接。
  6. 新文可访问后，在以下旧文指定小节末各加一句，保留原发布日期和已有链接。仅新增回链不刷新旧文发布日期。
     - `/blog/how-to-animate-a-photo-with-ai/` 的 `Step 1: Choose a Photo That Is Easy to Animate` 末尾添加 `Before uploading, use the [source image checklist for AI video](https://vidou.ai/blog/source-image-checklist-for-ai-video/) to see how much of the photo survives your crop.`
     - `/blog/realistic-image-to-video-motion/` 的 `Choose a Source That Already Explains the Action` 末尾添加 `Use this [source image checklist](https://vidou.ai/blog/source-image-checklist-for-ai-video/) to check whether the last position of the movement fits inside your frame.`

```markdown
# Source Image Checklist for AI Video: Resolution, Framing and Subject Space

Choose the photo that still shows the whole action after you crop it for the video. Check the smallest detail that matters, the edge the subject will move toward, and the point where it touches the ground or another object. If any of those disappear, change the crop or choose a different shot before you upload.

Look at the fox above. There’s plenty of snow in front of its nose, but its tail almost touches the left edge. You have room for a step to the right. A wide sweep of the tail to the left would take it out of frame. The same photo earns two different answers depending on what you want to move.

## Run these five checks before uploading

Open a copy of the original in a photo editor. Set the crop to the shape of your finished video and leave the crop handles visible while you work.

| Check | What to look for | What to do if it fails |
| --- | --- | --- |
| Resolution | The smallest essential detail is distinct at actual size. | Find the original file or use a closer shot. |
| Framing | The crop includes the start and intended end of the action. | Slide the crop toward the destination. |
| Subject space | There’s a clear path between those two positions. | Shorten the movement or use a wider view. |
| Separation | You can trace the moving edge against the background. | Choose a frame with less overlap. |
| Contact | You can see where the subject rests, grips or pivots. | Pick an angle that reveals the support. |

If you’re still deciding where the clip will appear, use this [guide to AI video aspect ratios](https://vidou.ai/blog/ai-video-aspect-ratio/) to pick a frame shape first. Keep a separate crop for each version you plan to make.

## Measure the pixels left after cropping

Suppose you have a landscape photo that measures 4000 × 3000 pixels. You want a vertical 9:16 clip. Keeping the full height gives you a strip about 1688 pixels wide. You can slide that strip left or right, but you lose more than half the original width either way.

Now suppose the fox measures 1900 pixels from tail to nose in that original. Even with perfect focus and a generous file size, the full animal won’t fit inside the vertical strip. You can work that out before opening a video tool.

Here’s how to repeat the calculation for a tall crop of your own.

1. Read the original height in pixels from the file information.
2. Multiply that height by the width of the target ratio and divide by its height. For a 9:16 crop, multiply by 9 and divide by 16.
3. Set the crop box to that width and the full image height. Check what falls outside it.

For a wide crop from a tall photo, start with the original width instead. A 2400 pixel wide portrait gives you 1350 pixels of height for a 16:9 frame. Move that shallow rectangle up and down. Can you keep both the dancer’s raised hands and the floor under their feet?

These numbers describe the space available in your file. They say nothing about an uploader’s minimum dimensions or the resolution of a finished clip.

### Inspect one small detail at 100%

View the cropped copy at 100% zoom. Pick a detail you’ll need to recognize during playback, such as the gap between two fingers, the corner of an eye or a small letter on a bottle. Look for doubled outlines, square patches of color or a bright fringe around the edge.

Then check the same spot in the original. If the letter looks clean there but breaks up in a copy saved from a message, make a fresh crop from the original. If you can’t read it in either file, try a closer photograph. Enlarging a blurry label gives you a bigger label to inspect, with no reliable way to verify the missing letters.

## Leave space in the direction of travel

Picture the last frame. Place a fingertip where the fox’s nose should finish. Now look down at the ground directly below that spot. A branch, a rock or a sudden drop in the snow might interrupt the step even when the space at head height looks clear.

For a simple way to preview the move, duplicate the photo as a layer in your editor. Lower the top layer’s opacity until you can see both copies. Slide the upper copy a short distance to the right and check the two outlines against the crop. Ignore the doubled background. You’re using the second outline to estimate how much room the animal takes up at the end.

This works for a rough position check. A walking fox will bend its legs and shift its weight. Leave a little extra space for the paw that reaches forward. For a rotating object, check the widest point of the turn as well. An umbrella can fit when closed and extend beyond both sides of the frame as it opens.

**Pause here and try a tighter crop.** If the fox’s head and shoulders fill the frame, what action still fits? An ear turning toward a sound gives you a usable portrait idea even when the full step is gone.

## Trace the outline and the point of contact

![A teal mug on an oak table with a clear handle opening and space above the rim](/images/blog/source-image-mug.jpg)

*Follow the inside of the handle, then the dark line where the mug meets the table. Both give you a shape to check during playback.*

Imagine you want a thin curl of steam above this mug. Cover the empty wall above the rim with your hand. That’s what you lose when you crop tightly around the cup. Restore enough wall to see the curl rise and fade, and keep a narrow strip of wood below the base so you can tell if the mug lifts.

Now trace the inside of the handle with your eyes. The wall is visible through the opening. If a second cup sat directly behind it, the two rims might cross that small gap. When choosing between photos, look for one where you can follow the entire inner curve without switching from one object to the other.

The same check applies to a portrait. Follow the jaw from the ear to the chin. If a dark scarf blends into the jawline, look through adjacent photos for a slight change in angle that opens a gap. For a blink, give priority to the eyelids. For a nod, pay closer attention to the chin and collar.

## Decide whether to recrop, change the action or reshoot

Say you’ve photographed a bicycle leaning against a wall. You want the front wheel to spin. The tire fits inside the frame, but a parked car hides the bottom third of the wheel.

- **Recrop** if the whole wheel is visible in the original and only your chosen frame cuts it off.
- **Change the action** if the photo is irreplaceable. A ribbon on the handlebar could flutter while the bicycle stays still.
- **Reshoot** if the wheel is the point of the clip. Move until you can see the rim all the way around, then lift the front tire clear of the ground on a visible stand so it can spin freely.

This decision gets easier when you write down what the viewer must see. For a bicycle repair tutorial, a fluttering ribbon won’t explain how to check a wheel. For a quiet street scene, it might be all the movement you need.

## Check the first clip against the still

Keep the cropped photo open beside the [free Image to Video generator](https://vidou.ai/#image-to-video) so you can refer to it as you describe one action. For the mug, try this prompt.

> A thin wisp of steam rises from the center of the mug, bends gently to the right and fades. The mug rests on the table. The camera stays still.

Pause the clip where the steam bends farthest. Can you still see the wall above it? Does the opening in the handle keep its shape? Is the base still touching the same patch of wood?

If the steam runs out of room, go back to the original and include more wall. Keep the prompt unchanged for that attempt. If the still has plenty of room and the cup itself changes shape, use the [Image to Video troubleshooting guide](https://vidou.ai/blog/image-to-video-problems-fixes/) to narrow down the problem. If the shapes hold but the steam stops abruptly, work on [making the motion look more realistic](https://vidou.ai/blog/realistic-image-to-video-motion/).

*AI assisted with the writing and created the two still illustrations. The crop calculations use hypothetical file dimensions. The prompt is an example, and the illustrations do not show Vidou video results.*

[Animate Your Photo](https://vidou.ai/#image-to-video)
```

- 验收标准：新文 URL 返回 200、可索引、Canonical 自指，列表和 Sitemap 各收录一次。核对署名、日期、分享字段与结构化数据。桌面和手机页面无横向溢出，两组图片清晰、无裁切、加载策略正确。正文三条博客链接可达，两个旧文回链生效，唯一正文工具链接与末尾按钮均定位至首页工具区。
- 不要修改：其他文章、工具界面、首页、全站导航、既有 URL、公共模板与无关内容。
