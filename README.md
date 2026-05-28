# HrefNet

HrefNet 是一个面向技术调研、数字档案与网络资源稳定性监测的开源元数据索引项目。项目定位为“外链的知识库”，通过结构化目录、场景化分类与可用性聚合，帮助开发者、研究人员与信息整理者管理分布在多个独立域名下的技术资源。HrefNet 不存储任何实际内容，仅提供对外部 URL 的引用、描述与组织形式。

目标用户包括：需要长期维护外部链接清单的文档工程师、开展多站点网络内容分析的安全研究人员、以及希望借助开源工具链管理个人知识收藏夹的高级用户。HrefNet 解决的核心问题是：大量有价值的网络资源因链接失效、域名变更或缺乏索引而难以复用。

## 功能概览

- **外链元数据标准化** 对每条 URL 记录域名、协议类型、预期状态码与内容主题标签，支持 JSON 与 YAML 两种导出格式。
- **批量链接可用性检查** 内置基于 curl 的异步检测模块，可输出 HTTP 状态码分布表与响应时间分位数。
- **多级目录自动生成** 根据用户提供的原始 URL 列表，按域名后缀、路径深度与关键词自动生成三层文档树。
- **场景标签推荐系统** 基于规则引擎（而非机器学习）对 URL 添加“学术”“个人站点”“技术博客”“论坛归档”等标签。
- **静态站点脚手架** 运行 `hrefnet build` 命令后可直接生成可供 GitHub Pages 或任意 Web 服务器部署的 HTML 目录页。
- **URL 快照对比模式** 支持两次扫描结果对比，输出新增、失效、重定向变化的差异报告。
- **忽略规则配置** 通过 `.hrefignore` 文件排除特定子路径或参数化的动态链接，避免重复检测。

## 应用场景

- **技术文档长期维护** 文档团队在发布 API 参考手册或工具链指南时，将外部引用链接交由 HrefNet 管理，每月自动生成可用性报告并更新文档中的“最后访问时间”字段。
- **个人数字花园的链接审计** 个人知识库作者使用 HrefNet 扫描其 wiki 或 markdown 笔记中所有裸域名，快速发现已经变成 404 或被劫持的参考来源。
- **开源项目 README 的链接清单管理** 项目维护者将代码仓库中散落的“相关项目”或“友情链接”汇总到一个中心配置文件，由 HrefNet 统一渲染成表格并嵌入 README。
- **网络内容迁移辅助分析** 在某个社区的多个二级域名关停前，通过 HrefNet 批量抓取链接关系图，识别最频繁被引用的外部资源并优先归档。

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/hrefnet-archive/hrefnet.git
cd hrefnet

# 2. 安装依赖（需要 Python 3.9+ 及 pip）
pip install -r requirements.txt

# 3. 使用示例配置文件运行检测
python hrefnet scan --input sample_urls.txt --output report.json

# 4. 生成静态站点
python hrefnet build --source report.json --docs ./public
```

## 安装要求

| 依赖 | 必需 | 说明 |
| :--- | :--- | :--- |
| Python | 3.9 至 3.11 | 核心运行环境，3.12 暂未完成兼容性测试 |
| curl | 是 | 用于实际执行 HTTP 请求，需在 PATH 中可用 |
| Git | 是 | 克隆仓库及后续版本更新 |
| aiohttp | 是 | 异步 HTTP 客户端库，通过 pip 安装 |
| pytest | 否 | 仅当运行单元测试套件时需要 |
| jinja2 | 是 | 生成静态 HTML 站点所需模板引擎 |
| requests | 否 | 若 curl 不可用时可作为回退选项 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
| :--- | :--- | :--- |
| 用户手册 | docs/user-guide.md | 如何编写 `hrefnet.toml` 配置文件？如何执行第一次扫描？ |
| 参考手册 | docs/reference/cli.md | `scan`、`build`、`diff` 三个命令的完整参数列表。 |
| 贡献指南 | docs/contributing/hooks.md | 添加新的 URL 预处理插件需要实现哪些钩子函数？ |
| 设计说明 | docs/architecture/url-normalizer.md | 对于裸域名、带 `www.` 或不带协议头的 URL 如何统一规范化？ |

## 资源列表

本项目收录并定期检测以下外部资源。所有 URL 均按原始提供形式原样列出，未添加或修改协议与主机名。

技术博客与个人站点

emotionalphotography.net
hsn33.net

教育机构与学术相关

pkuschool.net
tjzhenxin.net

其它归档资源

fxhikaku.net

## 项目结构

```
hrefnet/
├── hrefnet/                      # 主代码包
│   ├── __init__.py               # 版本号与公开 API 导出
│   ├── scanner.py                # 异步 URL 扫描与状态检测核心
│   ├── normalizer.py             # URL 规范化（严格保持用户原格式）
│   ├── builder.py                # 静态站点生成器
│   └── rules/                    # 标签规则引擎子模块
│       ├── __init__.py
│       ├── domain_tags.yml       # 域名到场景标签的映射表
│       └── custom_rules.py       # 允许用户覆盖的规则示例
├── tests/                        # 单元测试与集成测试
│   ├── test_scanner.py           # 模拟 HTTP 响应的测试用例
│   ├── test_normalizer.py        # 验证 URL 原样输出逻辑
│   └── fixtures/                 # 固定的测试输入（含裸域名列表）
├── docs/                         # 用户文档与设计文档
│   ├── user-guide.md
│   ├── reference/
│   └── architecture/
├── sample/                       # 示例配置与输入文件
│   ├── sample_urls.txt           # 包含本文档全部 5 个 URL 的示例
│   └── hrefnet.toml              # 完整注释的配置文件模板
├── public/                       # 构建输出目录（git 忽略，仅在生成站点后出现）
├── requirements.txt              # Python 依赖列表
└── .hrefignore                   # 忽略规则示例：*.local, */archive/*
```

## 贡献指南

1. **克隆并设置开发环境**  
   派生本仓库到个人账号，执行 `python -m venv venv` 并激活，随后运行 `pip install -r requirements-dev.txt`。

2. **遵循 URL 原样保留原则**  
   任何对 URL 字符串的修改（包括大小写转换、添加尾部斜杠、协议升级）将被 CI 自动拒绝。提交前请执行 `python tests/test_normalizer.py` 验证。

3. **添加新的场景标签规则**  
   编辑 `hrefnet/rules/domain_tags.yml`，遵循现有缩进格式为新域名添加标签。修改后需同时更新 `tests/fixtures/tagging_cases.json` 中的预期输出。

4. **提交拉取请求前的检查清单**  
   - 运行 `pytest tests/` 确保全部通过。  
   - 运行 `python hrefnet scan --sample sample/sample_urls.txt --output /tmp/test.json` 确保无运行时错误。  
   - 更新 `CHANGELOG.md` 中未发布版本的条目。

5. **报告链接失效问题**  
   请在本仓库的 Issues 页面选择“URL 失效报告”模板，粘贴原始 URL 以及从命令行获得的 HTTP 状态码截图。

## 常见问题

**Q: 为什么我的 URL 是裸域名（如 emotionalphotography.net），但检测报告显示无法访问？**  
A: HrefNet 严格遵循用户输入的格式，不会自动添加 `http://` 或 `https://`。如果 URL 不含协议头，检测模块会依次尝试 `http://` 和 `https://` 两个协议，并记录最先响应的状态。如果两个均失败，将标记为“无可用协议”。建议在配置文件中通过 `default_protocol = "https"` 显式指定偏好。

**Q: 如何批量添加超过 1000 条 URL 而不触发请求限流？**  
A: 使用 `--concurrency 5` 参数将并发请求数限制到 5。同时可在 `hrefnet.toml` 中设置 `delay_between_requests = 0.5`（单位秒）。HrefNet 默认不包含自动退避算法，高并发扫描目标域名时请自行评估对方服务器的承受能力。

**Q: 项目本身会存储或缓存外部网站的内容吗？**  
A: 不会。HrefNet 仅记录 HTTP 响应头中的状态码、`Content-Type` 以及响应时间。不下载响应体，不保存页面截图，不复制任何文本内容。所有扫描结果均为元数据（URL 列表 + 状态码 + 时间戳）。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:38:31
