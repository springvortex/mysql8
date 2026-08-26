# MySQL 8.0 源码与内核实战

这是部署在 `uhaiin.com/mysql8/` 的 MySQL 8.0 源码阅读站。内容从源码全景、编译调试和核心模块地图开始，覆盖 Parser、优化器、执行器、InnoDB 存储引擎、事务、锁、复制、DDL 和性能诊断。

## 站点信息

| 项 | 值 |
|---|---|
| 线上地址 | `https://uhaiin.com/mysql8/` |
| `baseurl` | `/mysql8` |
| 文章数 | 32 篇 |
| 发布日期 | 2026-01-01 至 2026-02-01 |
| License | Apache-2.0 |

## 内容路径

- `_posts/`：31 章正文和 1 篇速查手册，每章一篇博客。
- `_config.yml`：站点标题、路径、导航、访问计数和推荐阅读配置。
- `static/`：站点样式、脚本、图片和生成的静态资源。
- `.github/workflows/`：GitHub Pages 的 Jekyll 构建、热门文章生成、压缩和检查流程。

内容覆盖连接与线程模型、AST、代价模型、元数据、表空间页面、B+Tree、记录格式、Buffer Pool、Change Buffer、AHI、Undo 版本链、Redo 与 WAL、锁系统、Purge、后台线程、组复制、原子 DDL、Parallel Query、Clone Plugin 和源码视角诊断。

## 本地预览

```bash
bundle install
npm ci
./blog.sh run
```

默认访问 `http://localhost:8080/mysql8/`。`blog.sh` 是 Bash 脚本，Windows 下建议在 Git Bash 或 WSL 中执行。

## 维护约定

- 新增或修订章节时只改 `_posts/`，保持文件名日期和章节顺序一致。
- 不要改 `_config.yml` 中的 `baseurl: '/mysql8'`；RSS、canonical、sitemap 和静态资源地址都依赖它。
- 推送 `main` 后，GitHub Actions 会自动构建并发布站点。
