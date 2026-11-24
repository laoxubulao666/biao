# 电波表离线对时工具 · 中文官网

官网使用纯 HTML、CSS 和 JavaScript。将本目录完整部署到任意静态托管服务即可。

- `index.html` 是产品介绍、支持制式、应用界面截图和使用指南。
- `support.html` 提供收波故障排查、备份说明和开发者邮箱。
- `privacy.html` 对应应用内隐私政策，包含本机存储、联网校时、设备权限和数据删除说明。

## 本地预览

在项目根目录运行以下命令，然后打开 `http://127.0.0.1:8000/`。

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

## 发布信息

网站公开部署后，可将完整的 `support.html`、`privacy.html` 地址填入 App Store Connect。获得正式商店链接后再加入下载入口。若域名需要展示备案信息，请在页脚填入真实备案号和链接。可将首页的 `og:image` 换成实际部署后的 HTTPS 绝对地址，供分享平台获取预览图。

## 素材来源

- 图标取自应用品牌资产，产品界面取自项目的 iPhone 模拟器截图，档案和历史为演示数据。
- [首页手表摄影图](assets/watch-hero.webp)由内置 ImageGen 生成。
- Noto Sans SC 与 Noto Serif SC 为随站点携带的字体子集，许可文本随文件提供。

<details>
<summary>首页摄影图生成提示词</summary>

> Use case: product-mockup. Asset type: premium Chinese consumer product website hero photography, background only. Wide landscape 3:2 image. Photorealistic dark horology editorial macro photo. A single unbranded brushed stainless steel analog radio-controlled wristwatch with black charcoal dial, simple unnumbered baton indices and champagne gold minute and hour hands around 10:08, worn black woven strap, angled diagonally from lower left to upper right, resting on an anthracite workbench. The watch face is distinctly legible and entirely on right half around x=69%, y=51%, lug and strap can recede into upper-right and lower-mid shadows. Leftmost 40% mostly very dark warm charcoal negative space (#10100e) to blend with adjacent real website text. The watch occupies about 55% of canvas width, rendered as a real object, strong focus on cut bezel and face, realistic fine metal surface sculpture. A sharply controlled warm amber key light skims the top-right and steel edges, rich black shadows and subtle falloff, black and antique champagne palette, no sci-fi radio arcs, no drifting particles, no theatrics, no hands or people, no phone. Fine detail, tasteful cinematic grade, editorial luxury equipment photography. No text, no letters, no brand mark, no signature, no watermark, no website UI.

</details>
