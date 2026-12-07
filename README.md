# 服务主页

一个单文件静态页（`index.html`），不依赖框架、外链字体或 CDN，断网也能打开。

## 本地预览

```powershell
cd E:\AI\portfolio\site
E:\AI\venv\data\Scripts\python.exe -m http.server 8099 --bind 127.0.0.1
```

浏览器打开 `http://127.0.0.1:8099/`。

## 部署

### GitHub Pages

1. 新建仓库（例如 `data-automation`），把 `site/` 里的文件放到仓库根目录。
2. Settings → Pages → Source: `Deploy from a branch` → `main` / `root`。
3. 等 1–2 分钟，访问 `https://你的用户名.github.io/data-automation/`。

> 本机 `github.com` 不稳定时，用浏览器上传或 Gitee Pages。

### Gitee Pages

1. 新建仓库，上传 `site/` 内容。
2. 服务 → Gitee Pages → 部署（可能需要实名）。
3. 免费版有时需要手动更新，适合先上线。

### Cloudflare Pages / Vercel

把 `site/` 目录拖进去即可；没有构建步骤，输出目录就是根目录。

## 对外信息

对外信息只放在 `index.html` 末尾的 `SITE` 对象里：

```js
var SITE = {
  name:  "独立开发者",                                // 页脚署名 / 昵称
  email: "cp8886669991@gmail.com",                    // 接单邮箱
  repo:  "https://github.com/cpbackend/monitor-kit"   // 源码仓库地址
};
```

`name` 是中性署名，可以保留。页面通过 `data-site-text` / `data-site-href` / `data-site-mailto`
三个属性回填；静态 HTML 里也写了同一份值，作为禁用 JS 时的兜底。

换邮箱或仓库时，`SITE` 和静态兜底要一起改。下面这条命令命中 5 行属正常（1 处 SITE 邮箱 +
1 处静态 mailto + 1 处 SITE 仓库 + 2 处静态仓库链接）：

```powershell
Select-String -Path index.html -Pattern 'cp8886669991|cpbackend/monitor-kit'
```

少于 5 行说明有兜底被删；多于 5 行说明有标签绕过了 `SITE` 直接写死。邮箱或仓库为空、或仍是
占位符时，页脚自检会在控制台报警。

另外 `assets/preview.png`、`assets/terminal.png` 必须是真实运行截图，不能拼贴或编造。

## 设计规范

`DESIGN.md` 是本页的设计系统（颜色 token、字号阶梯、组件状态、间距、响应式断点、文案口径），
按 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的九段式格式写成。
改版、加区块、换配色前先把它丢给 agent，产出一致性会明显好于口述。

里面也记了对比度实测值和修复记录：`--orange` 只用于 24px 以上的大字和装饰，小字统一走
`--orange-2`（光底 4.79–5.70:1），主按钮底色 `--orange-cta`（白字 4.88:1），键盘焦点环已补。
剩余已知项：移动端没有菜单、缺 OG 图和 favicon。

`preview.html` 是同一套 token 的可视化目录（色板、字号阶梯、按钮、组件、间距、阴影、断点），
可点击色块复制 hex，右上角可切夜间。它是手工镜像，改 `index.html` 的 `:root` 时要一起改。

## 截图怎么更新

```powershell
cd E:\AI\portfolio\monitor-kit
E:\AI\venv\data\Scripts\python.exe demo\run_demo.py
```

然后重新渲染 `docs/preview.html` 截图（或直接用你自己的终端截图）。
`assets/terminal.png` 是 `preview.png` 的裁剪版，只保留终端区域，用于首屏。

## 文案原则

- 不写「最专业/第一/保证」这类绝对化用语。
- 不编客户评价、不写不存在的案例。
- 价格写「起」，范围写清「不含」。
- 合规边界放在首屏和 FAQ，不藏着。

## 文件

```text
site/
├─ index.html          单页（内联 CSS/JS，末尾有 SITE 配置）
├─ DESIGN.md           设计系统，给 agent 读
├─ preview.html        视觉目录（色板/字号/组件，可切夜间）
├─ assets/
│  ├─ preview.png      完整运行截图（含标题）
│  └─ terminal.png     终端区域裁剪（首屏用）
├─ robots.txt
└─ README.md
```
