---
site_id: "vidou"
name: "Vidou"
production_url: "https://vidou.ai/"
changelog_url: "not_established"
delivery_method: "not_established"
target_repository: "not_established"
default_branch: "not_established"
updated_at: "2026-12-26"
---

# Vidou 当前待办事项

## 已批准任务

### 发布博客文章 How to Stop AI Video Flickering

- 优先级：P1
- 页面或界面：`https://vidou.ai/blog/how-to-stop-ai-video-flickering/`、Blog 列表、XML Sitemap 及下方两篇旧文。
- 当前问题与线上证据：新文地址返回 404。现有常见问题指南在第 5 节简述闪烁与抖动，本篇帮助读者定位首次出现闪烁的版本，再区分整体亮度、局部纹理和轮廓变化，并演示如何单独简化原图中的干扰纹理。
- 修改要求：
  1. 下方英文标题、元数据、正文、表格、提示词、图注、披露、链接、按钮和回链均为发布定稿，按现有英文 Blog 模板逐字集成。若发现事实与线上冲突或素材缺失、损坏、规格不符，停止并退回，不自行改写、生成或替换素材。
  2. Slug 为 `how-to-stop-ai-video-flickering`，Canonical 为 `https://vidou.ai/blog/how-to-stop-ai-video-flickering/`。Title 为 `How to Stop AI Video Flickering and Texture Shimmer | Vidou`。Meta Description 与列表摘要为 `Find where AI video flickering starts, tell brightness pulses from texture shimmer and fix the source image, motion prompt or export that needs attention.`。H1 只渲染定稿首行一次，分类 `Guide`，阅读时长 `7 min read`，显示 `By Vidou`，作者指向 `https://vidou.ai/about/`。保留面包屑。
  3. Open Graph 使用 og:type 为 article、og:title 同 H1、og:description 同 Meta Description、og:url 同 Canonical、og:image 为 `https://vidou.ai/images/blog/flicker-vase.jpg`，宽高 1536×864，alt 同封面。Twitter Card 使用 summary_large_image，title、description、image、image:alt 同 OG。输出一份 BlogPosting，headline、description、image、mainEntityOfPage 分别对应 H1、Meta Description、封面绝对 URL、Canonical。author 和 publisher 均为名称 Vidou、url 为上述 About 地址的 Organization。列表和 Sitemap 各加入一次新文。可见日期、列表日期、time、datePublished、dateModified、分享日期和 Sitemap lastmod 均采用实际首次公开日期，机器字段用 ISO 格式。
  4. 将 `assets/vidou-blog/how-to-stop-ai-video-flickering/` 中四张 JPEG 原样发布到 `https://vidou.ai/images/blog/`，文件名不变。每组依次为 1536×864、768×432，声明 width、height、1536w 和 768w 的 srcset，sizes 沿用既有文章模板。
     - 封面 `flicker-vase.jpg`、`flicker-vase-768w.jpg` 放在 H1 后首段前，呈现需要观察的墙面、布纹和瓶口，优先加载，兼作列表和分享图。Alt 为 `Terracotta vase with an olive twig on a striped towel against a pale green wall`。
     - 正文图 `flicker-pulse.jpg`、`flicker-pulse-768w.jpg` 放在正文标记处，按定稿 alt 和图注渲染一次，延迟加载，完整显示三格静态亮度变化示意，不做闪动动画。
  5. 正文唯一工具锚文本为 `AI Image Editor`，末尾 `Edit Your Source Image` 渲染为独立按钮，两者均指向 `https://vidou.ai/image-edit/`。保留原图预处理的用途说明。正文中段加粗提示和图片均不加链接。三段提示词各自使用独立引用块。
  6. 新文可访问后，在以下两篇旧文对应小节末各添加一句，保留原发布日期和已有链接，不因新增回链单独刷新日期。
     - `/blog/image-to-video-problems-fixes/` 的 `5. The Video Flickers or Jitters` 末尾添加 `For a closer look at brightness pulses and shimmering textures, follow this guide to [stopping AI video flickering](https://vidou.ai/blog/how-to-stop-ai-video-flickering/).`
     - `/blog/source-image-checklist-for-ai-video/` 的 `Inspect one small detail at 100%` 末尾添加 `If a pattern looks sharp in the still but sparkles in motion, learn how to [trace flicker back to the source image or export](https://vidou.ai/blog/how-to-stop-ai-video-flickering/).`

```markdown
# How to Stop AI Video Flickering

Pause just before the flash and step through the next few frames. If the whole picture gets brighter and darker, try a fixed camera and steady lighting. If only a fine pattern shimmers, check that detail in the source image. If the original clip looks clean and the flicker appears after editing, start with the export.

You can make that first decision without generating another video. All you need is the original clip, a player or editor that lets you step one frame at a time, and a few seconds around the problem.

## Find the first version that flickers

Imagine you made a short clip from the vase photo above. The olive leaves are supposed to sway once. When you preview the finished post on your phone, something near the bottom of the picture seems to sparkle.

Before rewriting the prompt, line up the versions you have. Find the same moment in each one using a visible event, such as the top leaf reaching its farthest point to the left. A timestamp can be misleading if you trimmed the beginning of the shot.

| Where you first see the problem | What to check next |
| --- | --- |
| Original generated clip | Check the wall, towel and vase rim as described below. |
| Editing timeline | Disable the most recent effect and replay the same section. |
| Exported file | Export a short section with the original clip’s dimensions and frame rate. |
| Uploaded post or one player | Play the local export on the same device at a similar size. |

Keep the earliest clean version. If a local export looks fine and the posted copy flashes, making another clip from the same photo puts you several steps away from the point where the problem appeared.

## Check three places in the same frames

Find one frame that looks wrong. Look at the frame immediately before it and the one immediately after it. If the change takes longer, step farther in each direction until you can see where it starts and ends.

![Three views of a terracotta vase with the wall, vase and towel brighter in the middle panel](/images/blog/flicker-pulse.jpg)

*Illustration of a brightness pulse. Compare the wall first, then the shaded side of the vase. Both brighten in the middle panel and darken again on the right.*

### 1. Watch a plain patch of wall

Pick a spot away from the leaf shadow. Does it get lighter at the same instant as the dark side of the vase and the wood along the bottom edge? If those separate areas rise and fall together, treat the problem as a change in overall brightness.

Now look at the shadow itself. A leaf turning toward the light can move its shadow across the wall. If the shadow follows the leaf and the rest of the wall stays steady, you may want to keep that movement. It tells the viewer which direction the light is coming from.

### 2. Follow one stripe on the towel

Choose a dark stripe where it bends over the front fold. Follow it through the same frames. Does it briefly split into two, disappear or trade places with a neighboring line while the fold stays put? That points to a local texture problem.

View the file at its actual pixel size, then at the size you plan to publish. If the sparkle appears only in the smaller view, check a short export at that delivery size before changing the photo. A preview at full size can hide the very problem your audience will see.

### 3. Trace the rim of the vase

Watch the distance between the stem and the inside edge of the rim. If the opening becomes narrower and wider while the stem stays put, the vase is changing shape. If the rim, table edge and wall all jump sideways together, the whole view is shifting.

Those two problems call for different fixes. For a changing outline, simplify the action near the rim. For a jumping view, remove camera movement from the next attempt. The [guide to common Image to Video problems](https://vidou.ai/blog/image-to-video-problems-fixes/) also covers changes to faces, hands and backgrounds.

## If the whole picture pulses, simplify the lighting

Read the prompt once just for words that invite the light to change. A request for “sunlight dancing through leaves” gives the scene a reason to brighten and dim. Decide whether that effect matters more than seeing one small movement clearly.

For the vase, suppose the original direction was this.

> A slow push toward the vase as sunlight flickers through trees and the olive leaves sway in a breeze.

If the brightness is the main distraction, keep the camera move for the first revision and change only the lighting direction.

> A slow push toward the vase as the olive leaves sway in a breeze. Soft daylight comes steadily from the left. The pale wall keeps the same brightness throughout the shot.

If the wall still pulses, try the same wording with “The camera stays still” in place of the push. Keep the source file, crop and output settings unchanged. A single clean take gives you something usable, though it can’t tell you for certain which instruction made the difference.

**Stop and replay the shot at normal speed.** Can you follow the leaf without being drawn to the wall? If so, check the ending before spending another attempt on a fault you only notice while stepping through frames.

## If one texture shimmers, change the smallest possible area

First check the original still. Zoom in on the fold. If the stripes already break into small blocks there, look for a cleaner copy of the photo. The [source image checklist for AI video](https://vidou.ai/blog/source-image-checklist-for-ai-video/) explains how to check what detail survives a crop.

If the source is sharp, decide whether the pattern belongs to the subject. In a shop video for the vase, the towel may be a prop you can change. In an ad for the towel, its stripe spacing and color are part of what someone is buying.

For the vase shot, sign in to Vidou’s [AI Image Editor](https://vidou.ai/image-edit/), upload a copy of the original still and describe one change. Choose the same aspect ratio as your working crop and review the displayed credit requirement. This step prepares a new source photo for another generation. It leaves your existing video untouched.

> Replace the navy stripes on the folded towel with plain cream fabric. Keep the fold, the vase base, the olive twig, the wall color and the direction of the shadow unchanged.

Compare the edited still with the original before animating it. Check where the vase meets the fabric. If the bottom looks flatter, the shadow has shifted or the neck has changed shape, set that edit aside. A quiet background is little help if the product looks different.

If the towel is the product, keep the original photo. Try holding the camera still while only the leaf tips move. For a close view of the weave, cut to a separate detail photograph that shows the actual fabric.

## If the problem appears after editing, isolate the step

Duplicate a short section of the timeline that contains the fault. Keep a little clean footage on both sides so you can judge the transition. Use the same player and viewing size for each export.

1. Export the original section without effects or speed changes. Check the moment you marked earlier.
2. If it looks clean, restore one operation at a time. Start with the crop, then add any speed change, sharpening and color adjustments in the order you used them.
3. When the shimmer returns, turn off just that operation and export the section again. If the issue disappears, try a lighter setting or leave the operation off.

Suppose the stripes look fine until you add sharpening. Compare the two exports at phone size. Look at the stripe edges and the outline of the vase together. You may find the rim already looks clear enough to use the version without extra sharpening.

## Decide how much of the clip to keep

A brief flash near the end might cost you only a few frames. Trim back to the last clean moment and watch the cut into the next shot. If the leaf appears to freeze halfway through a swing, try cutting at the instant it changes direction. The [guide to realistic motion](https://vidou.ai/blog/realistic-image-to-video-motion/) explains how to find a natural stopping point.

When the flicker runs through the entire shot, return to the first version where you saw it. Write down the location, the visible change and the next edit in one sentence. “The wall stays steady, but the stripes sparkle after sharpening, so I’ll export without it” gives you a specific fix to verify before you start over.

*AI assisted with the writing and illustrations. The vase sequence is a constructed example of a brightness change. The prompts and editing scenarios are illustrative and do not report results from a Vidou test.*

[Edit Your Source Image](https://vidou.ai/image-edit/)
```

- 验收标准：页面返回 200、可索引、Canonical 自指，列表与 Sitemap 各收录一次。核对署名、日期、分享字段和结构化数据。桌面及手机端无横向溢出，表格自动换行，两组图片清晰且完整。三条相关文章链接、两条旧文回链可达。正文仅有一个功能页锚文本，点击它和末尾按钮均进入 Image Editor 页面。
- 不要修改：其他文章、工具页面、首页、既有 URL、导航和公共模板。
