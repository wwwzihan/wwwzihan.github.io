+++
title = 'Hugo 博客使用注意事项'
date = '2026-05-17T12:10:00+08:00'
draft = true
description = '记录维护 Embodied Ambition 博客时容易忘记的操作和注意事项。'
tags = ['Hugo', 'GitHub Pages', 'note']
categories = ['record']
+++

这篇是给自己看的维护笔记。默认 `draft = true`，不会发布到网站；如果以后想公开，再改成 `draft = false`。

## 1. 项目根目录

以后执行 Hugo 和 Git 命令时，先确认自己在项目根目录：

```powershell
cd E:\Notes\EmbodiedAmbition
```

项目根目录里应该能看到：

```text
hugo.toml
content/
themes/
.github/
.gitignore
```

不要在 `E:\Notes` 根目录里误操作这个博客项目。

## 2. 新建博客文章

推荐用 Hugo 命令创建：

```powershell
hugo new post/my-new-post.md
```

文章会生成在：

```text
content/post/my-new-post.md
```

文件名建议使用英文小写和短横线：

```text
reading-notes.md
weekly-log-2026-05-17.md
hugo-setup.md
```

尽量避免空格、中文文件名和特殊符号，网址会更清晰。

## 3. 发布前检查 Front Matter

每篇文章顶部的配置叫 Front Matter，例如：

```toml
+++
title = '文章标题'
date = '2026-05-17T12:00:00+08:00'
draft = false
tags = ['Hugo']
categories = ['record']
+++
```

注意：

- `title`：文章标题。
- `date`：发布时间。
- `draft = true`：草稿，不会在正式网站显示。
- `draft = false`：正式发布。
- `tags`：标签，可以多个。
- `categories`：分类，可以多个。

写完准备发布时，记得把：

```toml
draft = true
```

改成：

```toml
draft = false
```

## 4. 本地预览

普通预览：

```powershell
hugo server
```

如果想预览草稿：

```powershell
hugo server -D
```

然后打开终端显示的本地地址，一般是：

```text
http://localhost:1313/
```

## 5. GitHub Pages 部署

你的仓库是用户主页仓库：

```text
wwwzihan/wwwzihan.github.io
```

所以 `hugo.toml` 里的 `baseURL` 应该是：

```toml
baseURL = 'https://wwwzihan.github.io/'
```

不用加仓库名。

部署工作流必须放在：

```text
.github/workflows/hugo.yaml
```

不要放成：

```text
.github/hugo.yaml
.github/hugo.yml
.github/hugo.yqml
```

GitHub Actions 不会识别这些位置或错误扩展名。

## 6. 提交和推送流程

每次写完文章或改完配置后：

```powershell
git status
git add .
git commit -m "post: add my new post"
git push
```

推送后，GitHub Actions 会自动构建并部署网站。

可以到 GitHub 仓库的 `Actions` 页面查看部署是否成功。

## 7. 不要手动维护 public 目录

`public/` 是 Hugo 自动生成的网站结果。使用 GitHub Actions 部署时，通常不需要提交它。

`.gitignore` 里应包含：

```gitignore
public/
.hugo_build.lock
```

平时主要编辑：

```text
content/
hugo.toml
static/
assets/
.github/workflows/hugo.yaml
```

不要把主要内容写到 `public/` 里，因为下次构建可能会被覆盖。

## 8. 主题 PaperMod

`themes/PaperMod` 是主题目录，通常作为 Git submodule 管理。

日常写博客时，一般不要直接改：

```text
themes/PaperMod/
```

如果 VS Code 的源代码管理里同时出现 `EmbodiedAmbition` 和 `PaperMod`，优先提交 `EmbodiedAmbition`，不要随便提交 `PaperMod`。

## 9. 搜索页和归档页

如果菜单里有：

```toml
url = '/archives/'
url = '/search/'
```

就需要对应文件：

```text
content/archives.md
content/search.md
```

搜索功能还需要 `hugo.toml` 中有：

```toml
[outputs]
home = ['HTML', 'RSS', 'JSON']
```

注意是 `[outputs]`，不是 `[output]`。

## 10. 图片放置方式

简单做法：把图片放到：

```text
static/images/
```

然后在文章中引用：

```markdown
![图片说明](/images/example.jpg)
```

如果以后图片很多，可以按文章建立子文件夹：

```text
static/images/my-new-post/example.jpg
```

引用：

```markdown
![图片说明](/images/my-new-post/example.jpg)
```

## 11. 常见问题

### 页面 404

检查：

- GitHub Pages 是否设置为 `GitHub Actions`。
- `.github/workflows/hugo.yaml` 是否存在。
- GitHub Actions 是否构建成功。
- `baseURL` 是否正确。
- 文章是否 `draft = false`。

### 文章没有显示

检查：

- 文件是否在 `content/post/` 下。
- Front Matter 是否完整。
- `draft` 是否为 `false`。
- 日期是否写成了很远的未来。

### TOML 报错

TOML 每一行配置都应该是：

```toml
key = value
```

不要留下不完整的行，例如：

```toml
Show
```

这种会导致 Hugo 无法读取配置。

## 12. 发布前快速检查清单

- [ ] 文件名是英文小写短横线。
- [ ] `title` 已修改。
- [ ] `date` 正确。
- [ ] `draft = false`。
- [ ] 标签和分类已填写。
- [ ] 本地 `hugo server` 预览正常。
- [ ] 已执行 `git add .`。
- [ ] 已提交 `git commit`。
- [ ] 已推送 `git push`。
- [ ] GitHub Actions 部署成功。
