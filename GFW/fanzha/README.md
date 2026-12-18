# 反诈提醒页模板

六个页面共用第一个 URL 的模板：HTML 结构、`css/style.css`、`js/jquery.min.js`、`js/script.js` 和页脚完全一致；只替换服务商 logo、主徽标、标题和提示文字。

## 页面

| 页面 | 文件 | 服务商 |
| --- | --- | --- |
| 组合页 | `all.html` | 中国移动、中国联通、中国电信 |
| 中国移动 | `china-mobile.html` | 中国移动 |
| 中国联通 | `china-unicom.html` | 中国联通 |
| 中国电信 | `china-telecom.html` | 中国电信 |
| 中国广电 | `china-broadnet.html` | 中国广电 |
| Cloudflare | `cloudflare.html` | Cloudflare |

## 来源

- 主模板：`https://xiaopi0213.github.io/`。`all.html` 对应第一页的组合版，保留其 HTML、CSS、jQuery 缩放脚本、二维码页脚和 ICP 文案。
- 中国广电：`http://fanzha-cbn.10099.com.cn/`，使用 `gd.jpg`（页头 logo）和 `gdtb.png`（主徽标）。
- 中国移动：`https://m.sd.10086.cn/sd_fe_service/html-yd/index.html`，使用 `yd.png` 和 `ydtb.png`。
- Cloudflare：`https://irec.moe/`，使用该页的 Cloudflare 文字 logo（`lt.png`，1365×439）和 Cloudflare 图标（`lttb.png`，332×276）；在本目录中分别重命名为 `img/cloudflare.png`、`img/cloudflare-tb.png`。
- 中国联通、中国电信使用主模板中的 `lt.png`/`lttb.png`、`dx.png`/`dxtb.png`。

## 统一处理

- 移除了主模板中的移动端 `browserRedirect()`；该函数原本会跳转到失效的 GitHub 编辑地址。
- 为保持“模板相同”，提示语、电话行和页脚统一采用第一页版本；各运营商原页脚（如 10086 的京 ICP、10099 的空页脚、irec 的 2021 版权）没有逐页保留。
- 六个页面共用第一页页脚：`Copyright © 2024 中国信息通信研究院 版权所有`、`湘ICP备19003307号-1`。
- 页面使用本地 jQuery 和 `script.js` 在窗口宽度小于 1600px 时缩放；模板按 1920×1080 设计，建议在该尺寸查看。源模板在 1600×900 会因主徽标换行而显得拥挤。
- 原始下载文件、未使用的备用图片和构建脚本在 `../_research/fanzha/`，不随 `error-pages.zip` 发布。

## 资源

```
fanzha/
├── all.html
├── china-mobile.html
├── china-unicom.html
├── china-telecom.html
├── china-broadnet.html
├── cloudflare.html
├── favicon.ico
├── css/style.css
├── js/jquery.min.js
├── js/script.js
└── img/
    ├── zg.png, gxb.png
    ├── gjfzzx.png, gxbfzzx.png
    ├── yd.png, ydtb.png
    ├── lt.png, lttb.png
    ├── dx.png, dxtb.png
    ├── gd.jpg, gdtb.png
    ├── cloudflare.png, cloudflare-tb.png
    └── azapp.png, azts.png, iosapp.png, pgts.png, gzh.png
```
