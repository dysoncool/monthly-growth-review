# 仓库说明（给维护者，也给接手改代码的 agent）

这个仓库是对外发布版：`monthly-growth-review`。自用版本不在这里，别混。

## 目录

| 路径 | 作用 |
|---|---|
| `skill/` | 随安装分发的技能本体（SKILL.md、scripts、templates、VERSION） |
| `bin/install.js` | npm 安装入口，把 `skill/` 复制进技能根 |
| `install.sh` | 不装 npm 时的安装脚本，逻辑同 install.js |
| `docs/` | 演示图 |
| `AGENTS.md` | 本文件：仓库结构、改代码前必读、发版规则 |

## 改代码前先读

1. **发版规则见本文「版本与发版」**：不为一处小改开新版，发前先报维护者。
2. **改任何脚本必须跑** `python3 skill/scripts/selftest.py`，要求 6/6。语法检查抓不到未定义变量，真跑一遍才知道。
3. **改模板必须跑** `python3 skill/scripts/check_page.py skill/templates/monthly-review-blank.html`，要求 19 项全过。
4. **模板的 CSS 与自用版逐字一致**，不要重新设计版式；页面样式只有模板一个来源。
5. **对外文本零内部信息**：不写客户真名、金额、本机路径、内部称谓、框架名。

## 版本与发版

版本号是给使用者的信号，不是维护者的日志。改一次发一次，号就失去信息量。

### 什么时候发

| 情况 | 版本 | 是否等窗口 |
|---|---|---|
| 装完跑不起来、一运行就崩 | 立刻发补丁版 | 不等 |
| 普通修复、文案、文档 | 攒批，合并进下一个补丁版 | 等 |
| 新增功能，用法不变 | 小版本（1.2.0） | 等 |
| 改命令、改目录、改使用方式 | 大版本（2.0.0），提前通知并给迁移办法 | 等 |

发布窗口：每周日晚上一次。攒够变更再发，不为一处小改单独开版。

### 发布前必过三道

```bash
python3 skill/scripts/selftest.py        # 六个脚本各真跑一遍，必须 6/6
python3 skill/scripts/check_page.py skill/templates/monthly-review-blank.html   # 19 项
npx -y monthly-growth-review@<版本> --target /tmp/check-install   # 空目录实装
```

三道有一道不过，不发。

### 发之前先问

版本号发给用户之后收不回。发之前把「改了什么、为什么要发、影响谁」报给维护者，得到同意再执行。

### 不要重复发

同一个版本号发两次会报 409。npm 上已发布的版本撤不回，只能 `npm deprecate` 标记。

### 安装路径冲突（维护者本机）

对外技能与自用技能同名，装进同一个技能根会互相覆盖。

不要另建 `skills-public` 之类目录——不在 agent 加载路径里，装了读不到。维护者本机只留自用版本，对外版本只在仓库维护；验安装用临时目录：

```bash
npx -y monthly-growth-review@<版本> --target /tmp/mgr-check
rm -rf /tmp/mgr-check
```

### 版本号三处同号

`skill/VERSION`、`package.json`、模板头部 `<!-- template: x.y.z -->` 必须一致，`check_update.py` 会比对线上。

## 提交

作者固定 `dysoncool <dysoncool@users.noreply.github.com>`，提交信息用中文，一句话说清改了什么。
