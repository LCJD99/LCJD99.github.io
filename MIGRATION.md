# Hexo 到 Jekyll/al-folio 迁移记录

## 基线与备份

- 当前 Jekyll 基线：`LCJD99/LCJD99.github.io` 的 `main` 分支，提交 `a39400eb34f3dda75822def19e0ec3780e89e761`。
- 原 Hexo 仓库：`c7c0481ae2727bbf7f9b5857ed78b3f459c27510`，其 `themes/pure` 子仓库为 `f0c975b9f2a503e9e10e368c7e5c201cc92d120`。
- 完整备份：`/Users/lcjd/Documents/BlogBackups/blog-hexo-to-jekyll-20261213-135223/`。
- 备份包含原 Hexo 全目录、Jekyll 来源全目录、两个仓库的完整 Git bundle、工作区补丁、迁移前状态清单及六篇已删除文章；`SHA256SUMS` 记录校验值。
- 原 Hexo 的 `.git` 已移入备份目录 `original-hexo-git/.git`，可与原始提交和工作区补丁配合恢复。

## 已迁移文章

| Jekyll 文件                                            | 原 Hexo 文件                                                 | 说明                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `_posts/2024-04-02-seuforum-technology-stack.md`       | `source/_posts/SEUForum-Stack.md`                            | 从旧 HEAD 恢复                                                             |
| `_posts/2023-10-01-csapp-lab1.md`                      | `source/_posts/Course/csapp/Lab1.md`                         | 保留未提交版本；日期补零                                                   |
| `_posts/2023-10-15-csapp-lab2.md`                      | `source/_posts/Course/csapp/Lab2.md`                         | 保留未提交版本                                                             |
| `_posts/2023-10-21-csapp-lab3.md`                      | `source/_posts/Course/csapp/Lab3.md`                         | 保留未提交版本                                                             |
| `_posts/2023-10-25-csapp-lab4.md`                      | `source/_posts/Course/csapp/Lab4.md`                         | 保留未提交版本；三张本地图片迁入 `assets/img/hexo/`                        |
| `_posts/2024-03-04-cs61c-lab2.md`                      | `source/_posts/Course/cs61c/Lab2.md`                         | 与旧文件正文相同，但日期为 2024-03-04，旧文件为 2024-04-04；保留未提交版本 |
| `_posts/2024-04-12-computer-organization-lecture-2.md` | `source/_posts/Postgraduate/CS/Organization/Lecture2.md`     | 保留未提交版本                                                             |
| `_posts/2024-04-03-c-memory-management.md`             | `source/_posts/others/c-and-memory.md`                       | 与旧文件正文相同，分类由 CS61C 改为 others；保留未提交版本                 |
| `_posts/2024-04-04-c-format-output.md`                 | `source/_posts/others/c-format-output.md`                    | 与旧文件正文相同；保留未提交版本                                           |
| `_posts/2024-04-26-docker-basics.md`                   | `source/_posts/utils/docker/docker-1.md`                     | 保留未提交版本                                                             |
| `_posts/2024-04-15-git-basics.md`                      | `source/_posts/utils/git/git-1.md`                           | 旧文件日期为 2023-10-03 且缺一句正文；保留未提交版本                       |
| `_posts/2026-12-12-computer-use-agent-kv-cache.md`     | Obsidian `Computer Use Agent KV Cache 算法视角的优化方法.md` | 正文保持原样，标签 `vlm-kvcache`、`cv`                                     |

原 Hexo 自带 `hello-world.md` 是模板示例，未发布到 Jekyll；六篇重复旧文件均未重复导入。原 Hexo 的 `db.json`、`public/`、`node_modules/`、主题源码和配置作为旧站快照保存在备份中，不作为 Jekyll 内容保留。

## 验证范围

- Jekyll 继承来源仓库的个性化配置：博客名称、说明、导航入口、标签和分类显示列表，以及本地试用草稿。
- 使用 `blog-preview` Conda 环境做无 Docker 的本地 Jekyll 构建和预览；构建时将 `codex` 环境的 `jupyter-nbconvert` 加入 `PATH`，避免 Homebrew Python 缺少 `six`；未推送、部署或创建 PR。
- 12 篇新增文章的标题、日期、标签、分类和正文均已逐项比对；研究笔记正文逐字一致。Jekyll 生产构建成功，站内链接检查无失效引用，重复正文组为零。
- 原 Hexo 的永久链接从 `/:title/` 变为 `/blog/:year/:title/`，需要后续配置重定向才能保持旧站链接。
- 外部图片继续依赖知乎、Docker 和 Pro Git 的远端地址；本次不修改正文或下载这些外部资源。
- 远端检查发现六张知乎图片返回 HTTP 567、Docker 架构图返回 HTTP 404；两张 Pro Git 图片返回 HTTP 200。这些外部资源问题不影响本地构建，但上线后可能缺图。
- 保留旧正文的原始换行和空格；Prettier 检查会建议重排这 12 篇文章和本记录，本次没有批量格式化正文。
