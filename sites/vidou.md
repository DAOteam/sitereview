---
site_id: "vidou"
name: "Vidou"
production_url: "https://vidou.ai/"
changelog_url: "not_established"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-02"
---

# Vidou 当前待办事项

## 已批准任务

### 发布博客文章 9:16 vs 16:9 vs 1:1: Choosing an AI Video Aspect Ratio

- 优先级：`P1`
- 页面或界面：`https://vidou.ai/blog/ai-video-aspect-ratio/`、Blog 列表、XML Sitemap、TikTok 指南和镜头运动指南。
- 当前问题与线上证据：目标路径返回 HTTP 404，线上 Sitemap 中已有 TikTok 指南但没有本篇。现有 TikTok 指南聚焦竖屏短片，缺少一篇帮助读者按交付位置和画面内容在竖屏、横屏、方形之间选择的指南。高级工作区公开页面列出这三项比例。
- 修改要求：
  1. 使用下方英文定稿与指定元数据。
     - Slug：`ai-video-aspect-ratio`。Canonical：`https://vidou.ai/blog/ai-video-aspect-ratio/`。
     - SEO Title：`9:16 vs 16:9 vs 1:1: Choose an AI Video Aspect Ratio | Vidou`
     - Meta Description：`Choose between 9:16, 16:9, and 1:1 for AI video. See what each crop keeps and plan vertical, widescreen, and square versions from one source image.`
     - H1：`9:16 vs 16:9 vs 1:1: Choosing an AI Video Aspect Ratio`
     - 分类 `Guide`，阅读时长 `8 min read`，可见署名 `By Vidou`，作者链接到 `https://vidou.ai/about/`。
     - 可见日期、`time datetime`、Blog 卡片日期、`BlogPosting.datePublished` 与初次发布的 `dateModified`、Sitemap `lastmod` 使用实际首次公开日期。可见格式采用站点现有英文月日年格式，机器字段采用 ISO 日期。
     - Open Graph 使用 `article` 类型，标题同 H1，描述同 Meta Description，URL 同 canonical，图片使用下方 Hero 原图线上 URL，宽高 1536×864，Alt 与 Hero 一致。Twitter 使用 `summary_large_image` 和同一标题、描述、图片。
     - 按现有模板输出面包屑和一份 `BlogPosting`，其中 `headline` 同 H1、`description` 同 Meta Description、`image` 同 Hero 原图绝对 URL、`mainEntityOfPage` 指向 canonical、`author` 和 `publisher` 均为名称 `Vidou`、网址 `https://vidou.ai/about/` 的 `Organization`。保留其他现有全站结构化数据。
  2. 从 `assets/vidou-blog/ai-video-aspect-ratio/` 使用以下最终图片。四个文件均为 JPEG，线上路径为 `https://vidou.ai/images/blog/` 加对应文件名。
     - `ai-video-aspect-ratio-hero.jpg`（1536×864）和 `ai-video-aspect-ratio-hero-768w.jpg`（768×432）。放在 H1 下、正文开头前，同时作为 Blog 卡片及社交预览图。用于建立竖屏、横屏、方形的直观区别。Alt：`Three frames showing portrait, widescreen, and square compositions of a yellow vase`。
     - `ai-video-aspect-ratio-crop.jpg`（1536×864）和 `ai-video-aspect-ratio-crop-768w.jpg`（768×432）。放在 `Run a Center Crop Check on One Source` 的表格后。用于说明中心裁切如何缩减两侧空间，图中框线为概念示意。Alt：`Portrait and square crop guides over a widescreen still life`。Caption：`The vase stays central while the crop removes space at the sides. The guides are illustrative.`
     - 两组均声明 `width=1536`、`height=864`，配置 `768w` 与 `1536w` 的 `srcset`，沿用现有文章 `sizes`。Hero 优先加载，正文图延迟加载。素材不匹配时退回任务。
     - 配图由内置 ImageGen 生成。Hero 提示词：`Use case: stylized-concept. Wide 16:9 editorial blog hero, tactile architectural photography. A mustard-yellow ceramic vase with one bending stem on a pale blue plinth in a sunlit modern studio, seen behind three discrete physical aperture frames in distinctly tall portrait, widescreen landscape and square shapes, arranged as objects in a single coherent scene. Simple muted cobalt, ivory and ochre palette, crisp shadows, uncluttered margins. No text, labels, logos, UI, output claims or arrows.` 正文图提示词：`Use case: scientific-educational. Wide 16:9 editorial detail photo. Overhead view of a horizontal printed still life showing a yellow vase on a central blue plinth, a separate low prop far to the left and a hand reaching in from far right. Two thin translucent nested rectangular crop guides aligned at the print center, one visibly narrow and tall, one square. The surrounding photo stays visible. Restrained ivory and blue desk, no text, logos, measurements, labels or UI. Conceptual illustration only, not an exact geometry diagram.`
  3. 正文仅有一个工具锚文本 `Image to Video aspect ratio controls`，末尾 `Choose Your Video Aspect Ratio` 渲染为 CTA 按钮。两个链接均指向 `https://vidou.ai/image-to-video/`。下方标题、文案、提示、链接和图注均为发布定稿。

```markdown
# 9:16 vs 16:9 vs 1:1: Choosing an AI Video Aspect Ratio

Use **9:16** when the video is meant to fill a portrait screen, **16:9** when the shot needs a widescreen player or side-to-side space, and **1:1** when the placement calls for a square. Start with the shape of the final placement. Then check whether everything the viewer needs to see fits inside that frame throughout the shot.

For Image to Video, this choice affects the source image, where motion can happen, and how much room the editor has for captions. If you are new to the workflow, start with the [complete guide to AI Image to Video](https://vidou.ai/blog/ai-image-to-video-guide/). The steps below focus on framing decisions you can make while the source is still a photo.

## Pick the Ratio for the Placement

Aspect ratio is width divided by height. A 1080 × 1920 frame is 9:16, a 1920 × 1080 frame is 16:9, and a 1080 × 1080 frame is 1:1. These dimensions are examples. A larger file can have the same shape, and a change in resolution cannot bring a cropped hand or prop back into the frame.

| Ratio | Choose it when | Check before generating |
| --- | --- | --- |
| **9:16** | The video will sit in a full-height portrait placement or the subject benefits from space above and below | Can the subject and its movement fit without relying on the sides of the original image? |
| **16:9** | The video will sit in a widescreen player or needs room for two subjects, a demonstration, or a wide setting | Is the main action still easy to read with the extra width? |
| **1:1** | The page or campaign uses a square video slot and the action stays near one focal point | Is there room on all sides for the action, text, and final crop? |

Get the exact placement from the person or template receiving the file. A campaign with a portrait placement and a widescreen landing page has two distinct framing briefs. For the portrait brief, the [TikTok Image to Video workflow](https://vidou.ai/blog/image-to-video-for-tiktok/) covers preparing the source and checking it with overlays.

## Run a Center Crop Check on One Source

Take a widescreen source measuring 2560 × 1440. Draw three centered crop boxes inside it with the same 1440-pixel height. Keep the source and crop center fixed, and switch only the ratio. This isolates what the frame shape changes and can be repeated in any image editor that accepts numerical crop dimensions.

| Target | Crop from the same source | Width kept | Pixels removed from each side |
| --- | --- | --- | --- |
| 16:9 | 2560 × 1440 | 100% | 0 |
| 1:1 | 1440 × 1440 | 56.25% | 560 |
| 9:16 | 810 × 1440 | About 31.6% | 875 |

![Portrait and square crop guides over a widescreen still life](https://vidou.ai/images/blog/ai-video-aspect-ratio-crop.jpg)

*The vase stays central while the crop removes space at the sides. The guides are illustrative.*

To calculate another crop, multiply the unchanged height by the target width divided by the target height. For 9:16 here, 1440 × 9 ÷ 16 gives 810. Subtract that from 2560 and divide by two to get the cut from each side. For a portrait source going into a wider frame, keep the width and calculate the available crop height instead. The cropping then comes from the top and bottom.

Imagine a centered vase with a second object on the far left and a hand entering from the right. In the wide version, viewers can see both the hand and where it is going. A square crop can isolate the vase and part of the hand's path. A portrait crop might remove the starting position entirely. If the hand is essential to the narrative, slide the crop and check whether it fits at both ends of the move. If the hand and vase still cannot fit together, use a source with the objects closer together or design a separate portrait shot.

These calculations describe a manual crop at full height. Video generators and editors can fit, crop, or reframe inputs differently. Check the preview against the composition you planned before committing to a result.

## Plan the Movement Inside Each Shape

**9:16.** Start with a subject that reads quickly on a phone. A flower bending slightly, steam rising, or fabric settling can stay interesting inside a narrow frame. If a person looks sideways or reaches toward an edge, leave room on that side in the source and check the widest point of the action. A small push can quickly become too tight if the source already crops the forehead or hands.

**16:9.** Use the extra width when the relationship between objects matters. A wide view of a hand reaching for a vase can show the approach and the destination in the same shot. Keep the focal point clear. If the extra space contains distracting movement, simplify the background or hold the camera still.

**1:1.** Compose around a compact action, such as a reflection sliding across a bottle or a flower stem moving just above a vase. Check all four edges, especially if the source was a tall portrait and the square crop removes the top of the subject. A little breathing room at the start gives the action space to finish.

If the scene needs a pan, tilt, or push, consult the [camera movement guide for Image to Video](https://vidou.ai/blog/best-camera-movements-ai-image-to-video/). Sketch the first and last frames in each delivery shape before generating. Add a middle frame when a bend, turn, or reach is widest halfway through.

## Decide Whether One Clip Can Serve Three Placements

Make one master when the recognizable subject, its movement, and all must-keep details fit the tightest planned crop. A centered vase with a small highlight moving across its surface is a reasonable candidate. Export a short proof in each shape and inspect the proofs together. If the subject is too small in the wide version, consider a dedicated crop or a different composition for that placement.

Make separate versions when a crop changes what the shot communicates. In a product demo, the person, the product, and the action might all fit in 16:9, while the portrait version works better as a close detail of the hands. Use the same product colors and lighting so the versions feel related while giving each frame its own focal point.

A padded or professionally designed background can also preserve a wide shot inside a tall frame. Use that option when a client needs to retain the whole composition and has a layout that can use the open space. Stretching the picture to fill the frame changes the shape of faces, products, and other objects.

**Try it first:** place temporary crop guides on the still, sketch where the subject will move, and decide which details each version needs to keep.

## Set the Ratio Before Generating

Sign in to Vidou and use the [Image to Video aspect ratio controls](https://vidou.ai/image-to-video/) to select the planned output shape. Use the ratio setting to specify the frame. Use the prompt to describe what moves and what should remain stable. When producing a dedicated version, prepare a source at the same ratio so you can make the crop decision yourself.

For the vase example, a portrait version might use this direction:

> The flower stem sways gently while the vase and plinth stay fixed. Keep the camera still. Preserve the entire flower and vase silhouette inside the frame.

For a wider demonstration, keep a visible reference for the action you need:

> The visible hand moves slowly toward the vase and pauses beside it. Keep the camera still. Preserve the vase shape, the plinth, and the space between the hand and the vase.

Choose the source that actually shows a usable hand position before trying the second prompt. If the result clips the action, shorten the reach or change the composition. Increasing resolution alone leaves the same framing problem.

When you want to isolate how output shape affects framing, save the same source, prompt, and other available settings across attempts, and adjust only the ratio. Compare which details remain visible throughout each clip. Motion and framing can vary between generations, so use the previews to make a production decision about your own footage.

## Check the Export in Its Final Layout

Import each clip into a timeline with the target aspect ratio. Preview at the size people will actually use, then inspect the export itself. Check the opening, the point of largest movement, and the last frame in each variant.

1. **Verify the dimensions.** Check the exported file metadata to confirm width and height, especially after applying an export preset.
2. **Check the crop and scale.** Look for clipped hands and faces, stretched shapes, accidental borders, and labels that have become too small.
3. **Preview text and overlays.** Place the actual captions, controls, or surrounding page elements in the preview. Keep the important action clear when those elements overlap the video.
4. **Watch all the way through.** Review the point of maximum movement and the cut into the next shot. A crop that works for the first frame can still fail once the subject moves.

If the clip fits but the text overlaps the subject, move the text or reframe inside the editor. If the action has already been clipped in the source or generated clip, return to the source framing and create a version with more room. If the footage fits in one placement and loses its purpose in another, give the second placement a dedicated shot.

## Choose the Frame Your Shot Needs

Start with the delivery shape, check the source with a crop guide, and plan how the action fits from start to finish. Use 9:16 for a portrait placement, 16:9 when the shot needs width, and 1:1 for a square placement with compact action. Test a separate framing whenever the crop removes part of the story.

[Choose Your Video Aspect Ratio](https://vidou.ai/image-to-video/)

*Editorial note. Vidou's public workspace describes the available aspect ratio controls. The crop example uses calculated dimensions, and the prompts are illustrative. AI assisted the preparation of this guide and its editorial illustrations.*
```

  4. 在 Blog 列表按发布日期排序，使用 Hero、上述标题、分类、阅读时长和实际日期，卡片摘要为 `Choose the right frame for your AI video and see what changes when you crop one source to 9:16, 16:9, or 1:1.` 卡片指向 canonical。
  5. 在 `https://vidou.ai/blog/image-to-video-for-tiktok/` 的 `Choose 9:16 Before You Animate` 小节，将以 `A later article can compare` 开头的预告句替换为 `For other placements, use this guide to [choosing an AI video aspect ratio](https://vidou.ai/blog/ai-video-aspect-ratio/).` 在 `https://vidou.ai/blog/best-camera-movements-ai-image-to-video/` 首个比较表及图注之后、进入下一节之前，追加 `Check how much room each move has in your final frame with the [AI video aspect ratio guide](https://vidou.ai/blog/ai-video-aspect-ratio/).` 两篇旧文保留原始发布日期，按此次实际修改日期同步变更对应修改时间与 Sitemap。
  6. 将新 canonical 加入 XML Sitemap，确保正文和资源均公开可访问。
- 验收标准：目标页面返回 HTTP 200 并允许索引，canonical、社交预览、署名、发布日期和结构化数据一致。全文按定稿呈现，裁切表、两组提示词及复核步骤完整。正文恰有三条 Blog 内链、一条高级工具关键词锚文本及同目标 CTA。两处反向内链、Blog 卡片和 Sitemap 可在线验证。四张图片可加载，桌面和 390px 移动视口图片比例正确、表格可读、页面无横向溢出，链接键盘焦点可见。
- 不要修改：其他工具、登录、定价、导航、Footer、无关页面和博客。不要额外添加工具链接、生成效果排名或公开 Changelog 条目。
