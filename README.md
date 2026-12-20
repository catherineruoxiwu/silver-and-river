<h1 align="center">Silver &amp; River · 银星照相馆</h1>

<p align="center">
  <strong>One roll, one print. &nbsp; 一卷，一张。</strong><br>
  A black-and-white darkroom you can explore in your browser.
</p>

<p align="center">
  <a href="https://catherineruoxiwu.github.io/silver-and-river/?lang=en"><strong>Play in English</strong></a>
  &nbsp; · &nbsp;
  <a href="https://catherineruoxiwu.github.io/silver-and-river/?lang=zh"><strong>中文试玩</strong></a>
  &nbsp; · &nbsp;
  <a href="#中文指南">中文指南</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/catherineruoxiwu/silver-and-river/issues">Feedback</a>
</p>

![Inside Silver Star Studio under the red safelight: an enlarger on the left, four processing trays on the right, and three prints hanging above the bench.](docs/darkroom.jpg)

It's raining outside Silver Star Studio. Inside, there's a roll of film you shot over the weekend. You have 24 frames to choose from and a spot on the counter for one print.

**Silver & River** is a hands-on introduction to film photography. No darkroom experience needed. Set aside about 20 minutes for your first visit. A desktop browser with WebGL 2, a mouse and a keyboard works best.

## Your first roll

1. **Load the film.** Read the notice on the glass door. Practice threading a scrap of film onto a reel in daylight, then try it with the real roll in complete darkness.
2. **Develop the negatives.** Use prepared chemistry or mix your own. Develop, stop, fix and wash the film, then hang it to dry and cut it into five strips.
3. **Choose one frame.** Inspect the negatives on the lightbox. Scan your favorite, invert it and adjust the levels. Keep the original negative handy: that's what goes into the enlarger.
4. **Make a print.** Raise the enlarger head, frame the image and focus on the grain. Choose an aperture, expose a test strip and watch the image appear in the developer. Print again if you like. Leave your favorite on the counter.

### Try this: why does more light make a darker print?

At the default timer setting, the five bands on the test strip receive **4, 6, 8, 11 and 16 seconds** of light. Each band covers a different part of the scene. Click between times to compare the *same detail* in the simulated preview.

Now make two prints at **f/8**, one at **6 seconds** and one at **11 seconds**. Keep the framing and focus unchanged. More light means more dark metallic silver forms in the developer. Which print keeps the detail you care about?

## Back at the bench

- [Guided visit](https://catherineruoxiwu.github.io/silver-and-river/?lang=en) — Start at the shop or resume your last checkpoint.
- [Free darkroom](https://catherineruoxiwu.github.io/silver-and-river/?free=1&lang=en) — Pick any of ten stations. Practice without changing your story save.
- [Enlarger practice](https://catherineruoxiwu.github.io/silver-and-river/?bench=practice&lang=en) — Start with developed negatives and go straight to printing.

Drag to look around, use **WASD** to move and scroll to zoom. In the shop, **Space** turns you toward the next task. At the enlarger, **F** opens the grain focuser, **[** and **]** change the aperture, and **Space** starts the exposure. Press **?** for help.

Progress and the print you keep are stored in this browser on this site. Replay has its own save. Scans are simulated; no files are written to your computer. Processing clocks are accelerated, and the optical model is an approximation, not a calibrated darkroom recipe.

## 中文指南

雨天，推开银星照相馆的玻璃门。把周末拍的 24 格胶卷洗出来，挑一格，亲手印一张照片留在柜台。第一次进暗房也可以玩，建议留出约 20 分钟，使用支持 WebGL 2 的电脑浏览器和鼠标键盘。

从门上的招聘启事开始。先在白灯下用废片练习，再关掉所有灯，给真胶卷装片。冲洗、晾干、裁条后，在灯箱选一格，扫描看看正像。回到暗房，放进放大机的是**原底片**。调好构图、焦点和光圈，做一张五档试条，再决定整张照片要曝光多久。

不妨固定在 **f/8**，分别印 **6 秒**和 **11 秒**。看看暗部和亮部，哪一张留下了你想要的细节？

[继续主线](https://catherineruoxiwu.github.io/silver-and-river/?lang=zh) · [自由暗房](https://catherineruoxiwu.github.io/silver-and-river/?free=1&lang=zh) · [直接练习放大](https://catherineruoxiwu.github.io/silver-and-river/?bench=practice&lang=zh)

按 **?** 查看提示。右上角可切换语言，放大机里从手册切换。进度和作品保存在当前浏览器，重玩单独存档，自由暗房不改动主线。

## Run locally

This repository contains the **published web build** of the TypeScript and Three.js game. It includes the compiled JavaScript, styles and photographs. No Node.js installation or build step is required to play.

```sh
git clone https://github.com/catherineruoxiwu/silver-and-river.git
cd silver-and-river
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). Use the local server rather than opening `index.html` directly so the browser can load the JavaScript modules. Local and hosted saves are separate.

## Feedback

[Open an issue](https://github.com/catherineruoxiwu/silver-and-river/issues/new) in English or Chinese. For a bug, include your browser, screen size, station and the last action you took. If this was your first time in a darkroom, we'd especially like to know: **Where did you first hesitate, and what did you try next?**
