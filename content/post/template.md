+++
title = '文章标题'
date = '2026-05-17T12:00:00+08:00'
draft = true
description = '一句话概括这篇文章，便于搜索引擎和分享预览。'
tags = ['tag1', 'tag2']
categories = ['record']
series = []
# weight = 1
# cover.image = '/images/example.jpg'
# cover.alt = '封面图片说明'
# cover.caption = '图片来源或说明'
+++

> 使用方法：复制这个文件，改名为英文小写短横线格式，例如 `my-new-post.md`，然后修改上面的 Front Matter。正式发布前把 `draft = true` 改成 `draft = false`。

## 写作目标

- 这篇文章想记录什么？
- 读者看完后应该获得什么？
- 哪些内容需要后续补充？

## 摘要

这里写 2-4 句话概括全文。可以先粗略写，最后再回来修改。

## 正文

### 背景

这里写事情的背景、动机或问题来源。

### 过程 / 分析

这里写主要内容。

可以使用列表：

1. 第一点
2. 第二点
3. 第三点

也可以使用引用：

> 这里是一段引用或提醒。

### 代码示例

```python
print('Hello, Hugo')
```

### 数学公式

行内公式：$E = mc^2$

块级公式：

$$
E = mc^2
$$

### 图片

如果图片放在 `static/images/` 下，例如：

```text
static/images/example.jpg
```

文章里可以这样引用：

```markdown
![图片说明](/images/example.jpg)
```

## 总结

- 结论一
- 结论二
- 下一步行动

## 参考

- [参考链接标题](https://example.com/)
