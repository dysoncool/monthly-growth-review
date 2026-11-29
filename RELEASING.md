# 发布规则

版本号是给使用者的信号，不是维护者的日志。改一次发一次，号就失去信息量。

## 什么时候发

| 情况 | 版本 | 是否等窗口 |
|---|---|---|
| 装完跑不起来、一运行就崩 | 立刻发补丁版 | 不等 |
| 普通修复、文案、文档 | 攒批，合并进下一个补丁版 | 等 |
| 新增功能，用法不变 | 小版本（1.2.0） | 等 |
| 改命令、改目录、改使用方式 | 大版本（2.0.0），提前通知并给迁移办法 | 等 |

发布窗口：每周日晚上一次。攒够变更再发，不为一处小改单独开版。

## 发布前必过三道

```bash
python3 skill/scripts/selftest.py        # 六个脚本各真跑一遍，必须 6/6
python3 skill/scripts/check_page.py skill/templates/monthly-review-blank.html   # 19 项
npx -y monthly-growth-review@<版本> --target /tmp/check-install   # 空目录实装
```

三道有一道不过，不发。

## 发之前先问

版本号发给用户之后收不回。发之前把「改了什么、为什么要发、影响谁」报给维护者，得到同意再执行。

## 不要重复发

同一个版本号发两次会报 409。npm 上已发布的版本撤不回，只能 `npm deprecate` 标记。

## 安装路径冲突（本机维护者适用）

对外技能与自用技能同名，都叫 `monthly-growth-review`。装进同一个技能根，后装的会把先装的覆盖掉。

不要另建 `skills-public` 之类的目录——它不在 agent 的技能加载路径里，装了也读不到。

维护者本机的做法：自用版本留在技能根；对外版本只在仓库里维护，不装。需要本地验安装时，用临时目录，验完就删：

```bash
npx -y monthly-growth-review@<版本> --target /tmp/mgr-check
rm -rf /tmp/mgr-check
```
