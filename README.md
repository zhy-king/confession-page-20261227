# 表白互动页交付与部署说明

> **当前状态：已通过 GitHub Pages 完成公网 HTTPS 部署。**
>
> 公网地址：<https://zhy-king.github.io/confession-page-20261227/>
>
> 微信分享建议使用带版本参数的地址：<https://zhy-king.github.io/confession-page-20261227/?v=20261227.2>
>
> 直接将本地 `index.html` 文件发送到微信仍不能替代上述 HTTPS 网页地址。

## 交付内容

- `index.html`：唯一运行入口，约 149 KiB；HTML、CSS、JavaScript 和 5 张 WebP 插画均已内联。
- 插画顺序：初始与第 1 次拒绝使用第 1 张，第 2 次使用第 2 张，第 3 次使用第 3 张，第 4、5 次保持第 4 张，点击“可以”后使用第 5 张拥抱图。
- 按钮递进：蓝色“不可以”每次拒绝都明显缩小并更换文案，第 5 次淡出到 0 后隐藏并禁用；红色“可以”继续保留并完成成功流程。
- 运行时不需要 Node.js、后端、数据库、构建步骤、登录、JS-SDK、Cookie 或第三方依赖。
- 页面加载完成后不发起网络请求；断网不会影响已打开页面里的躲避、放大、旋转适配和成功态。
- `README.md`：仅供部署与验收查阅，不参与页面运行。

电脑上直接打开 `index.html` 可以预览；本地 `file:///.../confession-page/index.html` 只用于开发验收，不是微信交付地址。

## 部署到已有静态托管

以下步骤适用于已授权的 Cloudflare Pages、Netlify、Vercel、GitHub Pages、对象存储静态网站或自有 HTTPS 服务器。不要为本次发布新建陌生账号、购买域名或把令牌写进文件。

### 1. 上传目录

1. 在静态托管平台新建或选择已有站点。
2. 不需要构建命令；如果平台要求填写，构建命令留空，输出目录填 `confession-page`（或上传该目录内的 `index.html`）。
3. 将网站发布到独立域名或独立子目录；使用子目录时不要覆盖同站其他页面。
4. 使用平台提供的 HTTPS 证书，并确认最终地址是 `https://`。

### 2. 保持静态入口语义

- 站点根路径 `/`、站点子目录尾斜杠路径（如 `/confession-page/`）应由静态服务器直接返回 `index.html`。
- 响应必须是 `Content-Type: text/html; charset=utf-8`，不要设置为 `attachment`，不要启用“强制下载”。
- 不需要 SPA 重写规则，也不要让 `index.html` 依赖浏览器路径路由。
- 上传整个目录时，`README.md` 留在目录中不影响运行。

### 3. 推荐的响应头与缓存策略

HTML 入口建议使用可协商缓存，既让 CDN 能保存副本，也让微信每次重新验证：

```http
Content-Type: text/html; charset=utf-8
Content-Disposition: inline
Cache-Control: public, max-age=0, must-revalidate
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
```

Cloudflare Pages、Netlify 等可在平台控制台的 Headers 页面配置；Nginx 可在对应 `location` 中设置：

```nginx
add_header Cache-Control "public, max-age=0, must-revalidate" always;
add_header Content-Disposition "inline" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "no-referrer" always;
```

微信内置浏览器可能保留旧页面副本，因此每次实质更新后：

1. 先发布新的 `index.html`，保留上述重新验证策略。
2. 给分享地址加版本查询参数，例如 `https://你的域名/confession-page/?v=20261227.1`。
3. 下一次更新只递增参数，例如 `?v=20261228.1`；页面不依赖带哈希的文件名。
4. 若某台设备仍显示旧版，在微信页面菜单里选择“刷新”，或关闭该网页后重新点带新版本号的链接。

查询参数按完整 URL 区分微信与 CDN 缓存；`must-revalidate` 则保证缓存条目过期后不会继续使用未经确认的旧入口。

### 4. 上线后服务端检查

将下面命令中的地址替换成实际 HTTPS 地址：

```powershell
curl.exe -sS -D - -o NUL "https://你的域名/confession-page/"
curl.exe -sS -D - -o NUL "https://你的域名/confession-page/?v=20261227.1"
```

确认两个响应均为 `200`、正文类型为 `text/html`、没有 `Content-Disposition: attachment`，且 `Cache-Control` 与预期一致。若站点部署在独立域名根路径，再把第一条改为 `https://你的域名/` 检查。

### 5. 微信端最终验收

静态托管检查不能代替真机微信测试。拿到公网 HTTPS 地址后，分别用一台 iPhone 微信和一台安卓微信从聊天中点击链接，逐项确认：

- 不登录、不下载、不跳转外部浏览器，首屏直接显示捧花小熊、提问和两个按钮。
- 轻触蓝色“不可以”只计一次并立即躲开；连续操作后红色“可以”增大、蓝色按钮逐级缩小并换文案，第 5 次拒绝后蓝按钮消失，小熊至少出现 4 个不同表情。
- 点“可以”后约 0.3～0.5 秒进入双熊贴脸成功态，按钮消失且页面保持稳定。
- 切换深浅色模式、放大系统字号、横竖屏旋转、微信标题栏/工具栏收放后，无滚动条、裁切或遮挡。
- 页面切到后台再回来，状态不重置；已经按规则消失的蓝色按钮不会复现，其他按钮不消失。
- 更新版本后用新的 `?v=` 地址再次点击验证，不沿用旧画面。

## 当前已验证的范围

已在 Windows 本机 Chrome 157 中完成自动化模拟：桌面与移动视口、触摸单次计数、鼠标接近、冷却去重、五轮递进、旋转与动态高度重排、后台恢复、键盘 Tab/Enter/Space、成功态和减少动态效果。

GitHub Pages 公网地址已实测返回 `HTTP 200`、`text/html; charset=utf-8`，正文与本地交付的 153,359 字节一致，并已强制 HTTPS。真机 iPhone 微信和安卓微信表现仍需用实际手机点击该公网地址进行最终验收。
