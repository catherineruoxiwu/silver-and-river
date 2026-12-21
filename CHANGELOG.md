# Changelog / 更新日志

## [v0.0.4](https://github.com/catherineruoxiwu/silver-and-river/releases/tag/v0.0.4) — 2026-12-21

### 修复

- 计时器提示不再挡住加减键。拖动旋钮时，松手不会触发曝光或退出特写。
- 颗粒镜默认选取有纹理的中间调。点按或拖动负片小图可换取样点，不改变焦距。
- 试条结果页可直接「重做试条」或按 T，重新调节光圈和曝光范围。底片、构图、机头高度和对焦保持不变。

### Fixed

- Timer hints no longer cover the controls. Releasing the dial after a drag won't start an exposure or close the view.
- The grain focuser starts on a textured midtone. Tap or drag on the negative to sample another area without changing focus.
- Choose **Redo test strip** or press T to adjust the aperture and exposure range without choosing a full-sheet time. The negative, crop, head height and focus stay in place.

## [v0.0.3](https://github.com/catherineruoxiwu/silver-and-river/releases/tag/v0.0.3) — 2026-12-20

### 加载与性能

- 修复慢网下打开照相馆长时间没有反馈的问题。加载时显示当前阶段，失败后可重试。
- 开场不再等待三张装饰照片的原图，也不再提前搭建暗房。首屏压缩传输量从约 504 KB 降至 273 KB。
- 复用街景模型和材质，降低手机端场景与工作台的渲染开销。扫描和放大仍使用原始底片。

### Loading and performance

- Added loading status and a retry option so a slow connection no longer looks like a frozen screen.
- The opening scene no longer waits for full-size wall photos or builds the darkroom in advance. Compressed startup downloads dropped from about 504 KB to 273 KB.
- Reused street models and textures and reduced rendering costs on phones. Scanning and printing still use the original negatives.

## [v0.0.2](https://github.com/catherineruoxiwu/silver-and-river/releases/tag/v0.0.2) — 2026-12-20

### 修复

- 退出工位后再进入，已完成的配药、装片和扫描步骤不再重置。
- 修正练习卷与真卷的高度比例、器材位置和观察角度不一致的问题。
- 修复剪片头动画结束前点击片芯无响应的问题。
- 修复镜头尚未切到晾片柜就显示挂片提示的问题。
- 修复第五条底片只有四格却被拉伸到五格宽的问题。
- 修复点击放大机特写的空白区域会直接退回房间全景的问题。
- 修复曝光结束时立即点击导致镜头停在放大机下方的问题。
- 修复试条洗好前提前显示模拟成片的问题。
- 修复手机横屏下按钮间距不一致、部分控件被遮挡和小物件难以点中的问题。
- 移除自由暗房中误显示的教学提示和目标高亮。

### Fixed

- Returning to a station no longer resets completed mixing, loading or scanning steps.
- Matched cassette proportions, tool positions and camera angles between practice and real film loading.
- Taps on the reel during leader trimming are now queued instead of ignored.
- The hanging prompt no longer appears before the camera reaches the drying cabinet.
- The final four frames no longer stretch to fill a five-frame row.
- Clicking outside an enlarger close-up now returns to the enlarger instead of the room.
- Clicking just after exposure no longer blocks the camera move to the trays.
- Simulated print previews no longer appear before the test strip is processed.
- Corrected uneven button spacing, obscured controls and small touch targets on phones in landscape.
- Removed tutorial prompts and target highlights from Free Darkroom.
