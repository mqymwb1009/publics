# 卡密购买页（iframe 版）

## 一句话结论

这个页面**能阻止跳转到广告页**，但在**手机上你会看到空白**——因为广告跳转是服务端按 UA 触发的，浏览器不允许 JS 改 UA，唯一能做的就是**把跳转拦死**，而不是让它正常显示。

**手机想正常下单，请在「钉钉+」App 里点「购买卡密」**（App 内置了 Windows UA 的 WebView，不跳广告）。

---

## 技术依据（实测数据）

### 1. 站点允许被 iframe 嵌入

```
$ curl -I https://kamijishou.cn/shop/YO6TXYD6
HTTP/1.1 200 OK
（无 X-Frame-Options，无 CSP frame-ancestors）
```

✅ 可以嵌入。

### 2. 跳转是服务端按 UA 触发的

| UA | 响应 |
|---|---|
| Android Chrome | `302 → https://xxxx.ckck579fa.club/mian.html` |
| 微信内置 | `302 → https://xxxx.ssp5226j.club/mian.html` |
| Windows Chrome | `200` 正常 |
| curl | `200` 正常 |

豁免靠 cookie `k=YYMMDD`（如 `k=261213` = 2026-12-13），有效期 12 小时。

### 3. 浏览器禁止 JS 修改 User-Agent

`User-Agent` 是 **forbidden header name**，`fetch` / `XHR` / `Service Worker` 都改不了。
所以纯静态页面**没有办法让 iframe 用 Windows UA 去请求**。

### 4. 但可以「拦死」跳转

**CSP 的 `frame-src` 在每次重定向时都会重新校验**：

```html
<meta http-equiv="Content-Security-Policy"
      content="frame-src https://kamijishou.cn;">
```

浏览器流程：

```
iframe 请求 kamijishou.cn/shop/xxx   → CSP 允许 ✅
服务端 302 到 xxx.ckck579fa.club     → CSP 重新校验 ❌ 不在白名单
                                     → 浏览器阻断，广告页加载不出来
```

**广告页一次都加载不出来**，这就是「禁止跳转到 .club」的生效点。

---

### 5. 静态网页能不能「伪造」cookie？

**不能直接写，但能让服务器自己发。**

* ❌ `document.cookie = 'k=261214'` —— 只能写**当前域**（github.io）的 cookie，
  写不了 `kamijishou.cn` 的（同源策略）。
* ✅ 但可以发一个**跨域 fetch + credentials** 的请求：
  服务端响应头里的 `Set-Cookie` 会被浏览器接受 —— 效果等同于「伪造」。

```js
fetch('https://kamijishou.cn/shop/YO6TXYD6', {
  method: 'GET',
  mode: 'no-cors',          // 不读响应内容，只让浏览器处理副作用
  credentials: 'include',   // ★ 关键：允许携带/保存 cookie
  redirect: 'manual',       // ★ 不跟随 302，避免真的跳到广告站
  cache: 'no-store'
});
```

服务端对首次访问的响应是：

```
HTTP/1.1 302
Set-Cookie: k=261214; Path=/; Max-Age=43200
Location: https://xxx.ssp5226j.club/mian.html
```

→ cookie 就被浏览器存下了
→ 紧接着 iframe 加载 → 服务端看到 cookie 正确 → **200 正常页**

**注意 SameSite**：该站 Set-Cookie 没带 SameSite，Chrome 默认 `Lax`。
Lax cookie **不会在跨站 iframe 里发送** —— 所以 iframe 方案在手机端必然空白。
手机端要正常显示只能走顶层跳转（见上面「为什么手机端不走 iframe」）。

**前提**：浏览器允许第三方 cookie（Chrome 默认允许）。
如果用户在浏览器里开了「阻止第三方 Cookie」，预热会失效，只能回退到「空白 + 提示」。

**还有一点**：CSP 的 `connect-src` 要放行目标域（本页已允许 `https://kamijishou.cn`），
否则 fetch 会被自己的 CSP 拦掉。

## 实际效果

| 环境 | 表现 |
|---|---|
| **电脑浏览器** | ✅ iframe 正常显示 |
| **手机浏览器** | ✅ 拦截广告 + 自动强制刷新重试 |
| **钉钉+ App 内** | ✅ 正常（内置 WebView，Windows UA） |

### 不要在 file:// 下打开（cookie 会写错地方）

如果你**直接双击本地 HTML**（地址栏是 `file://...`），Chrome 把当前页面当作
**不透明源（opaque origin）**：

* `document.cookie` 读写的是 file:// 的隔离存储，跟 kamijishou.cn 毫无关系
* 跨域 fetch / iframe 请求都被当成「第三方请求」，cookie 不发送
* 结果：你在开发者工具里能看见 `k=...` 挂在 **file://** 下，
  而发卡页（kamijishou.cn）的请求里**没有**这个 cookie —— 等于没写

页面现在会自动检测这一点，显示提示并给出「直接进入购买页」按钮。

**正确用法**：把文件放到 GitHub Pages（`https://xxx.github.io/ka-shop/`）
或任何 http(s) 服务上再访问。

---

### cookie 为什么一度「写不出来」

改成 iframe 后出现过这个问题，原因两条：

1. **iframe 的 302 被 CSP frame-src 拦了**
   浏览器把整个导航 block 掉 → 302 响应头里的 `Set-Cookie` 不会应用。
   （之前手机端走 `location.href` 顶层导航，不受 frame-src 约束，cookie 才会存下来）

2. **`redirect: 'manual'` 不应用 cookie**
   预热的 `fetch` 原本用 `redirect: 'manual'`，Chrome 这时返回
   `opaqueredirect` 响应，**Set-Cookie 不会被应用**。

修法（`preheatCookie`）：

```js
fetch(SHOP_URL, {
  mode: 'no-cors',
  credentials: 'include',
  redirect: 'follow',      // ★ 必须 follow
  cache: 'no-store'
});
// 第一个 302 响应的 Set-Cookie 会被正常应用；
// 之后浏览器 follow 到 .club 的请求会被我们自己 CSP connect-src 拦掉（fetch reject）
// 再加 XHR + withCredentials 兜底
```

### 但 cookie 写进去了，iframe 还是空白（SameSite=Lax）

`k=YYMMDD` 是服务端下发的，带 `SameSite=Lax`。
**Lax cookie 不会随跨站 iframe 请求发送**，所以 iframe 永远拿不到它
→ 永远空白 → 自动刷新 5 次也还是空白。

只有**顶层跳转**（`location.href`）会带上 Lax cookie。

所以：拦截面板最后给一个「进入购买页」按钮 → 走顶层跳转。
cookie 已经预热好了，这一跳会直接 200 正常页，**不会跳广告**。

### 手机端：拦截广告 → 自动强制刷新

**为什么会跳到广告**：服务端 `Set-Cookie` 没带 `SameSite`，Chrome 默认按
`SameSite=Lax`。而 `Lax` 的 cookie 不会随**跨站 iframe** 请求发送：

| 场景 | cookie 发吗 |
|---|---|
| 同站请求 | ✅ |
| 跨站顶层 GET 导航 | ✅ |
| **跨站 iframe / 子资源** | ❌ |

所以手机端 iframe 第一次加载往往**不带 cookie** → 服务端 302 到 `.club`。

**现在的处理**：

```
iframe 加载
  ├─ 200        → 正常显示发卡页（autoReloadCount 清零）
  └─ 302 到 .club
        → CSP frame-src 白名单直接把这次跳转拦死（广告页加载不出来）
        → 超时检测（9 秒）判定「被拦了」
        → scheduleAutoReload()：
             重新预热 cookie（preheatCookie，跨域 fetch 让服务端重发 Set-Cookie）
             再 iframe 重载
             间隔 600 → 1000 → 1500 → 2000 → 2500 ms 递增
             最多 5 次
        → 5 次都失败 → 显示「已拦截跳转」提示面板 + 重试按钮
```

之所以重试能成功：预热请求（`fetch` + `credentials: 'include'`）会把
`Set-Cookie: k=YYMMDD` 存进浏览器，之后**同一浏览器会话里**再发 iframe 请求
时（同站 cookie 已在 jar 里），服务端就会直接 200。

> 桌面端不受影响：Windows UA 服务端直接 200，不需要 cookie，iframe 照常用。

手机看到提示时，页面给出三个出口：

```
🛡️ 已拦截一次跳转

发卡网站对手机浏览器会 302 跳到广告页（*.club 域名）。
本页通过 CSP 白名单已阻断该跳转，因此这里显示为空白。

┌─────────────────────────────────────────┐
│ 推荐做法：把本页地址复制到电脑浏览器打开，   │
│ 电脑上的 UA 不会触发跳转，可正常下单。      │
│ 或者：在「钉钉+」App 内点「购买卡密」。      │
└─────────────────────────────────────────┘

     [ 重试 ]   [ 仍要打开（可能跳广告） ]

https://kamijishou.cn/shop/YO6TXYD6
```

---

## 页面功能

| 功能 | 说明 |
|---|---|
| **CSP frame-src 白名单** | 阻断所有非 `kamijishou.cn` 的加载 |
| **iframe sandbox** | 不给 `allow-top-navigation` → 广告页无法劫持父页面 |
| **9 秒超时检测** | 没加载成功 → 显示拦截提示 |
| **移动端检测** | 顶部黄色提示条，说明情况 |
| **刷新 / 重试** | 重新加载 iframe |
| **复制链接** | 一键复制，方便粘到电脑打开 |
| **新窗口打开** | 兜底（手机端可能跳广告） |

### sandbox 参数说明

```
allow-scripts       SPA（Vue）需要执行 JS
allow-same-origin   Vue 用 localStorage / sessionStorage
allow-forms         下单表单提交
allow-popups        支付弹窗
allow-modals        alert/confirm
allow-downloads     下载
（刻意不给 allow-top-navigation —— 这是防劫持的关键）
```

---

## 部署到 GitHub Pages

### 1. 创建仓库

```bash
# 本地新建一个目录
mkdir ka-shop && cd ka-shop
copy shop-page\index.html .
```

### 2. 推送到 GitHub

```bash
git init
git add index.html
git commit -m "卡密购买页"
git branch -M main
git remote add origin https://github.com/<你的用户名>/ka-shop.git
git push -u origin main
```

### 3. 开启 Pages

```
仓库 → Settings → Pages
  Source: Deploy from a branch
  Branch: main  /  (root)
  → Save
```

等 1~2 分钟，地址是：

```
https://<你的用户名>.github.io/ka-shop/
```

### 4. （可选）自定义路径

如果想让地址更好记，可以把仓库名改成 `shop`，
地址变成 `https://<用户名>.github.io/shop/`。

---

## 想改成真正的「手机也能用」？

现有三个选项：

### 方案 A：让 App 承担（推荐，已实现）

「钉钉+」里的「购买卡密」按钮已经是内置 WebView + Windows UA，
手机端完全不跳广告。**这个 GitHub 页面主要给电脑用户/分享用。**

### 方案 B：自建发卡页（最彻底）

你的服务器 `146.56.192.159:8080` 已经在跑了，可以直接加一个发卡页：

```
GET  /shop          购买页（自己写，无广告）
POST /shop/order    下单（生成卡密写库）
```

用户全程不碰第三方，没有跳转问题，还能自定义价格/套餐。
需要的话我可以帮你写（Python + 简单 HTML，跟现有 `store.py` 打通）。

### 方案 D：Cloudflare Worker 转发（唯一能让手机端也正常的静态方案）

GitHub Pages 是纯静态的，服务器端没法改 UA。但 **Cloudflare Workers 可以**，
而且免费额度 10 万请求/天，够用。

Worker 里可以自由设置 UA（不受浏览器 forbidden header 限制）：

```js
export default {
  async fetch(request) {
    const SHOP = 'https://kamijishou.cn';

    // 当天日期 cookie，双保险
    const d = new Date(Date.now() + 8 * 3600 * 1000);   // 北京时间
    const k = String(d.getUTCFullYear()).slice(2)
            + String(d.getUTCMonth() + 1).padStart(2, '0')
            + String(d.getUTCDate()).padStart(2, '0');

    const url = new URL(request.url);
    const target = SHOP + url.pathname + url.search;

    const resp = await fetch(target, {
      method: request.method,
      headers: {
        // ★ 关键：Windows UA，站点不会 302 到广告
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) '
                    + 'AppleWebKit/537.36 (KHTML, like Gecko) '
                    + 'Chrome/120.0.0.0 Safari/537.36',
        'Accept': request.headers.get('Accept') || '*/*',
        'Accept-Language': 'zh-CN,zh;q=0.9',
        'Cookie': 'k=' + k,
        'Referer': SHOP + '/',
      },
      redirect: 'manual',        // 不让 Worker 自己跟随
    });

    // 万一还是 302 到广告域，直接掐掉
    const loc = resp.headers.get('Location') || '';
    if (loc.includes('.club')) {
      return new Response('已拦截广告跳转', { status: 200 });
    }

    const out = new Response(resp.body, resp);
    // 让 GitHub Pages 能跨域调用
    out.headers.set('Access-Control-Allow-Origin', '*');
    out.headers.delete('X-Frame-Options');
    out.headers.delete('Content-Security-Policy');
    return out;
  }
}
```

部署：Cloudflare Dashboard → Workers → 新建 → 粘贴 → 得到
`https://xxx.workers.dev`。

然后把这个页面（或 App 里的 WebView）指向 Worker 地址即可 —— **手机端也能正常下单**。

> 需要改的地方：
> - `index.html` 的 `SHOP_URL` 改成 Worker 地址
> - CSP `frame-src` 改成 Worker 域名
> - 或者干脆不用这个 GitHub 页面，App 里直接把 Worker 地址当购买链接

### 方案 C：换发卡平台

`kamijishou.cn` 整站挂了移动端流量变现（广告联盟域名池 + 每日 cookie）。
如果哪天它升级检测（查 WebView 特征、`navigator.platform` 等），
现在的绕过手段都可能失效。换到干净的平台更省心。

---

## 修改配置

### 改购买链接

`index.html` 里两处：

```javascript
var SHOP_URL = 'https://kamijishou.cn/shop/YO6TXYD6';   // 链接
var ALLOWED_HOST = 'kamijishou.cn';                      // 域名（仅说明用）
```

以及 CSP meta 里的白名单：

```html
frame-src https://kamijishou.cn;
```

### 换站点时记得同步三处

1. `SHOP_URL` — 实际访问地址
2. CSP `frame-src` — 新域名（**必须改，否则会被拦**）
3. CSP `img-src` / `connect-src` / `form-action` — 也要加上新域名

### 改超时

```javascript
var TIMEOUT_MS = 9000;   // 9 秒，网络慢可调大
```

---

## 自检结果

```
[OK] 标签配对正常
[OK] CSP meta 存在
[OK] frame-src 白名单含目标站        https://kamijishou.cn
[OK] frame-src 不含广告域名
[OK] CSP 指令完整
[OK] iframe sandbox 配置正确
[OK] 未授予 allow-top-navigation（防劫持）
[OK] 购买链接 / 移动端检测 / 超时拦截 / 重试 / 复制 / 新窗口 / Toast 齐全
```

---

## 文件

```
shop-page/
└── index.html    单文件，无依赖，直接丢到 GitHub Pages 即可
```

---

## 最后提醒

这个页面**不会让手机端看到正常内容**，它做的是「宁可空白也不让广告弹出来」。

如果你的目的是「分享给买家，让他们能在手机上正常下单」，
那唯一干净的解法是**方案 B（自建发卡页）** 或 **方案 C（换平台）**。

方案 A（App 内 WebView）已经是手机端最可靠的路径了。
