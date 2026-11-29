# 仓库说明（给维护者，也给接手改代码的 agent）

这个仓库是对外发布版：`monthly-growth-review`。自用版本不在这里，别混。

## 目录

| 路径 | 作用 |
|---|---|
| `skill/` | 随安装分发的技能本体（SKILL.md、scripts、templates、VERSION） |
| `bin/install.js` | npm 安装入口，把 `skill/` 复制进技能根 |
| `install.sh` | 不装 npm 时的安装脚本，逻辑同 install.js |
| `docs/` | 演示图 |
| `RELEASING.md` | 发布规则：什么时候发、发前必过哪三道、发前先问 |
| `AGENTS.md` | 本文件 |

## 改代码前先读

1. **发版规则在 `RELEASING.md`**：不为一处小改开新版，发前先报维护者。
2. **改任何脚本必须跑** `python3 skill/scripts/selftest.py`，要求 6/6。语法检查抓不到未定义变量，真跑一遍才知道。
3. **改模板必须跑** `python3 skill/scripts/check_page.py skill/templates/monthly-review-blank.html`，要求 19 项全过。
4. **模板的 CSS 与自用版逐字一致**，不要重新设计版式；页面样式只有模板一个来源。
5. **对外文本零内部信息**：不写客户真名、金额、本机路径、内部称谓、框架名。

## 版本

`skill/VERSION`、`package.json`、模板头部 `<!-- template: x.y.z -->` 三处必须同号，`check_update.py` 会比对线上。

## 提交

作者固定 `dysoncool <dysoncool@users.noreply.github.com>`，提交信息用中文，一句话说清改了什么。
