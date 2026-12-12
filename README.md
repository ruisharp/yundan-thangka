# 云丹唐卡工作室 · 公网发布包

上传本目录下全部文件到 GitHub 仓库根目录即可。

## 文件说明

| 文件 | 用途 | 公网地址 |
|---|---|---|
| `index.html` | 给客户看的展示页 | `https://用户名.github.io/仓库名/` |
| `admin.html` | 你自己用的管理台 | `https://用户名.github.io/仓库名/admin.html` |
| `config.js` | 全站内容数据 | `https://用户名.github.io/仓库名/config.js` |

## 发布步骤

1. 登录 GitHub，右上角 `+` → New repository，仓库名例如 `yundan-thangka`，选 **Public**，创建。
2. 进仓库 → `Add file` → `Upload files`，把本目录 4 个文件全部拖进去（不要传文件夹，只传文件）。
3. 底部点 `Commit changes`。
4. 进仓库 `Settings` → 左侧 `Pages` → `Source` 选 `Deploy from a branch`，Branch 选 `main`、目录 `/ (root)`，点 `Save`。
5. 等 1—2 分钟，页面顶部出现 `Your site is live at https://...` 即为发布成功。

## 改内容（两条路，选一条）

### 路线 A：改 admin.html（适合不碰代码）

1. 打开 `https://用户名.github.io/仓库名/admin.html`，左侧分类改内容，点【保存并生效】。
2. 点【下载 .js 文件】，得到 `config.js`。
3. 回 GitHub 仓库，点开 `config.js` → 右上角铅笔图标 → 全选删除 → 粘贴新内容 → `Commit changes`。
4. 1 分钟后所有访客看到新版。

注意：管理台在公网上改的内容只存在**你自己的浏览器**里，必须走上面第 2—3 步推到 GitHub，别人才看得到。

### 路线 B：直接改 config.js（适合批量改）

在 GitHub 上点开 `config.js` 编辑，数组里加一项或改文字，`Commit changes` 即可。只写要改的字段，没写的自动用 `index.html` 内置默认值；数组是整体替换，写几项就显示几项。

## 国内访问说明

`github.io` 在国内部分网络下访问不稳定。如果主要给国内客户看，建议在 `Settings` → `Pages` → `Custom domain` 绑定一个自己的域名（需能解析），或改用国内对象存储托管同一套文件。
