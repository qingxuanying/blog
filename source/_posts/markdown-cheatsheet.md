---
title: Markdown 常用语法速查
date: 2026-12-08 08:45:00
tags:
  - Markdown
  - 写作
categories:
  - 教程
---

Hexo 的文章就是普通 Markdown 文件。这里放一份常用语法清单，方便写东西时随手查。

<!-- more -->

## 标题

```markdown
# 一级标题
## 二级标题
### 三级标题
```

## 强调与删除线

```markdown
**加粗**、*斜体*、~~删除线~~、`行内代码`
```

效果：**加粗**、*斜体*、~~删除线~~、`行内代码`。

## 列表

```markdown
- 无序列表
- 第二项
  - 嵌套项

1. 有序列表
2. 第二项
```

任务列表：

- [x] 搭好博客
- [x] 换好主题
- [ ] 坚持写下去

## 引用

> 把复杂留给自己，把简单留给读者。
>
> —— 某个写文档的人

## 链接与图片

```markdown
[Hexo 官网](https://hexo.io/)
![头像](/images/avatar.svg)
```

## 表格

| 语法 | 作用 | 常用度 |
| --- | --- | :---: |
| `**粗体**` | 强调 | 高 |
| `` `代码` `` | 行内代码 | 高 |
| `> 引用` | 引用块 | 中 |
| `---` | 分隔线 | 中 |

## 代码块

````markdown
```js
const site = {
  generator: 'Hexo',
  hosting: 'GitHub Pages'
};
console.log(`Hello, ${site.generator}`);
```
````

```js
const site = {
  generator: 'Hexo',
  hosting: 'GitHub Pages'
};
console.log(`Hello, ${site.generator}`);
```

## 分隔线

```markdown
---
```

---

以上这些已经足够覆盖日常写作的绝大多数场景。剩下的排版细节，交给主题就好。
