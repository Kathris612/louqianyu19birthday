# 娄骞予 · 十九岁生日快乐

一个纯静态、零外部依赖的生日祝福网站。深墨蓝夜色、香槟金与灰粉玫瑰，核心是一只手绘质感的三层生日蛋糕。页面收件人为「娄骞予」，年龄为「19」，主题是「钢铁侠与星空」。

## 当前公网地址

<https://kathris612.github.io/louqianyu19birthday/>

站点发布在 GitHub Pages，其他电脑可直接访问，不依赖本地电脑保持开机。源码仓库：

<https://github.com/Kathris612/louqianyu19birthday>

## 这一版的特别设计

- **屋檐晚霞人物顶饰**：第一张照片（古建筑屋檐与晚霞下伸臂留影）裁成竖幅，嵌入金色圆角相框，立在蛋糕最上层，配暖橙色光晕
- **点亮蜡烛的钢铁侠与宇航员照片**：点亮蜡烛时，蛋糕两侧弹出第二张「钢铁侠」霓虹雨夜肖像与第三张「宇航员」星空肖像，同时出现流星轨迹和「LIGHT & STARS. 光与星海。」题字；吹灭蜡烛后照片卡片与题字退场，重新点亮会再次出现
- **主题音乐**：右上角「音乐」播放一首舒缓的《生日快乐》钢琴编曲，约 57 秒循环；由 Web Audio 实时合成，不需要外部音频文件
- **吹蜡烛暗场特效**：按下「许个愿 · 吹蜡烛」后，一阵暖光扫过蛋糕，烛火熄灭、轻烟升起，整页环境光渐暗
- **3D 翻转效果**：右下角「翻转」按钮让整个蛋糕连同相框完成一次 360° 翻转，翻到侧面时会扫过一层金色光晕
- **轻微 3D 视差**：桌面端移动鼠标时，蛋糕与相框会随视角轻轻倾斜
- 点击「许个愿 · 吹蜡烛」：烛火熄灭、轻烟升起、烟花与彩纸落下
- 点击蛋糕：撒下一小簇金色星光
- 响应式布局，支持手机、平板与桌面
- 尊重系统「减少动态效果」设置

## 本地预览

```bash
cd louqianyu19birthday
python -m http.server 8099
```

打开 <http://127.0.0.1:8099/>。

## 文件结构

```text
louqianyu19birthday/
├─ index.html              页面结构 + 手绘 SVG 蛋糕 + 金色相框 + 钢铁侠/宇航员照片卡片
├─ 404.html                同风格 404 页面
├─ css/
│  └─ style.css            视觉、照片卡片、流星、翻转动画与响应式布局
├─ js/
│  └─ main.js              星光、烟花、吹蜡烛、翻转、背景音乐与视差
├─ assets/
│  ├─ avatar.jpg           蛋糕顶部的屋檐晚霞人物照片（第一张图）
│  ├─ iron-man.jpg         蛋糕左侧的钢铁侠照片（第二张图）
│  ├─ astronaut.jpg        蛋糕右侧的宇航员照片（第三张图）
│  ├─ favicon.svg
│  └─ grain.svg
├─ og-image.png            1200 × 630 社交分享图
├─ robots.txt
├─ sitemap.xml
├─ _headers                Cloudflare Pages / Netlify 安全响应头
└─ README.md
```

## 修改名字和年龄

全局搜索 `娄骞予`，替换成新的名字。年龄出现在：

- `index.html` 中的 `19`、`NINETEEN`、`01 / 19`
- `404.html` 的标题与装饰数字
- `README.md` 与 `robots.txt` / `sitemap.xml` 中的地址

## 更换顶饰图片与两侧照片

1. 顶饰图片在 `assets/avatar.jpg`，竖向肖像比例显示效果最好；在 `index.html` 中搜索 `avatar.jpg` 即可找到引用位置。
2. 相框使用金色圆角矩形；如需调整，修改 `portraitClip` 和相框的 `rect` 坐标。
3. 蛋糕两侧照片分别是 `assets/iron-man.jpg` 与 `assets/astronaut.jpg`，对应 `index.html` 中 `.movie-card--hero` 与 `.movie-card--astronaut`。
4. 照片卡片由 CSS 的 `.cake-scene:not(.is-wished)` 控制：点亮（包括页面初始状态和重新点亮）时播放弹出动画，吹灭时由 `.cake-scene.is-wished` 隐藏；整体暗场仍由 `body.is-dimmed` 控制。
5. 星空主题的题字在 `index.html` 的 `.movie-label`，流星为 `.comet` 元素；不使用任何电影海报或角色剧照。

## 背景音乐

- 曲目：《生日快乐》轻柔钢琴编曲（Happy Birthday piano arrangement）
- 音频：Web Audio 实时合成，无外部音频文件；约 57 秒循环
- 编配：G 大调、约 70 BPM，前奏—主题—间奏—高八度主题—尾声；包含轻弦琶音伴奏、钢琴式泛音和柔和混响
- 播放：`js/main.js` 的 `AudioEngine`；点击右上角「音乐」开始/暂停，带淡入淡出

## 调整翻转动画

- 翻转时长：`css/style.css` 中 `.cake-3d.is-flipping .cake-svg` 的 `1.75s`，以及 `js/main.js` 中 `flipCake()` 的 `1820` 毫秒收尾时间。
- 翻转角度：修改 `@keyframes cakeFlip` 中的 `rotateY(...)`。
- 关闭翻转按钮：删除 `index.html` 中的 `#flip-btn`，或保留按钮但移除 `js/main.js` 中的 `flipButton.addEventListener("click", flipCake);`。

## 改祝福语与配色

在 `index.html` 中搜索：

- `十九岁，是风开始有了方向，`
- `愿你此后的每一天，`
- `愿望已被星光收好。十九岁的你，请继续发光。`

配色在 `css/style.css` 顶部的 `:root`：

```css
--ink: #090b11;          /* 背景 */
--gold: #d6b37a;         /* 金色 */
--ivory: #f7ede1;        /* 象牙白 */
--rose: #d6a39d;         /* 灰粉 */
```

## 绑定自定义域名（可选）

目前公网地址是 GitHub Pages 子路径。如之后注册了独立域名：

1. 在域名服务商处添加 CNAME：`www` → `kathris612.github.io`。
2. 在 GitHub 仓库的 **Settings → Pages → Custom domain** 填入域名并保存。
3. 开启 **Enforce HTTPS**。
4. 如需让分享图和 canonical 使用新域名，同步修改 `index.html`、`robots.txt`、`sitemap.xml` 中的地址。

## 技术说明

- 无构建步骤、无第三方 CDN、无外部字体请求；图片均保存在本地，断网也能完整打开。
- 背景音乐通过 Web Audio API 实时合成，首次点击「音乐」后才创建音频上下文，符合浏览器自动播放限制。
- 所有动画使用 CSS / Canvas，并为 `prefers-reduced-motion: reduce` 提供静态版本。
- 没有 Cookie、统计脚本或表单，不收集访问者数据。
