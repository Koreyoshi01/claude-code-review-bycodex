# 部署说明

这份文档站已经按 `GitHub Pages + Cloudflare` 路线配置好了。

目标域名：

- `https://claudecode.study`

已保留的现有子域名：

- `api.claudecode.study`

两者不冲突，因为它们是两条不同 DNS 记录。

## 我已经替你做好的部分

当前目录已经包含：

- `mkdocs.yml`
- `.github/workflows/deploy-docs.yml`
- `CNAME`
- `index.md`
- `.gitignore`

也就是说，文档站模板和 GitHub Pages 部署工作流已经就绪。

## 你还需要做的事

由于这台机器上没有 `gh`，而且当前目录也还不是一个已连接到 GitHub 的仓库，所以还剩两类动作：

1. 把当前目录推到 GitHub
2. 在 GitHub Pages 和 Cloudflare 上绑定域名

## 一、创建 GitHub 仓库并推送

建议仓库名直接使用：

- `claude-code-review-bycodex`

### 方式 A：在 GitHub 网页上创建

1. 打开 `https://github.com/new`
2. 仓库名填：`claude-code-review-bycodex`
3. Owner 选：`Koreyoshi01`
4. 先不要勾选 `README`、`.gitignore`、license
5. 创建仓库

然后在当前目录执行：

```powershell
cd C:\Users\susususu\OneDrive\Desktop\claudecode\claude-code-review-bycodex
git init
git branch -M main
git add .
git commit -m "docs: add Claude Code tutorial site"
git remote add origin https://github.com/Koreyoshi01/claude-code-review-bycodex.git
git push -u origin main
```

## 二、启用 GitHub Pages

仓库推上去后：

1. 进入仓库 `Settings`
2. 打开 `Pages`
3. `Source` 选择 `GitHub Actions`

因为 workflow 已经写好了，所以之后 push 到 `main` 会自动部署。

## 三、让 GitHub Pages 接受自定义域名

由于仓库里已经有 `CNAME` 文件，GitHub Pages 部署后通常会自动识别：

- `claudecode.study`

你只要在 `Settings -> Pages` 里确认：

- Custom domain 显示为 `claudecode.study`
- `Enforce HTTPS` 在证书签发完成后打开

## 四、Cloudflare DNS 怎么配

你已经在 Cloudflare 托管域名，所以只需要修改根域名记录，不要碰 `api.claudecode.study`。

### 保留现有 `api`

保留：

- `api` 的记录原样不动

### 给根域名 `claudecode.study` 指向 GitHub Pages

如果使用根域名，推荐这样配：

添加 4 条 `A` 记录：

```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

记录形式：

- Name: `@`
- Type: `A`
- IPv4 address: 上面四个地址分别各建一条

另外再加 1 条 `CNAME`：

- Name: `www`
- Target: `Koreyoshi01.github.io`

### Cloudflare 代理设置

建议先把这些记录设为：

- `DNS only`

等 GitHub Pages 证书和域名稳定后，如果你想再测试是否可以开代理，再单独切。

## 五、部署完成后的验证顺序

1. 先确认 GitHub Actions workflow 运行成功
2. 再确认 `https://<your-github-pages-url>` 能打开
3. 再确认 `https://claudecode.study` 能打开
4. 最后再打开 `Enforce HTTPS`

## 六、如果你想让我继续做

我现在已经把本地模板、站点配置、workflow、自定义域名文件都配好了。

如果你下一步愿意让我继续代做，我可以继续帮你做这两类增强：

1. 继续把教程扩成更完整的文档站结构
2. 帮你把首页、导航、专题文档再润成更像公开站点的版本
