# Rika · Codex 创作 Skills

7 项可安装到 Codex 的本地适配技能，按用途分为 3 类。

## 视频创作与运镜

| Skill | 用途 | 源码 | 下载 |
| --- | --- | --- | --- |
| 导演运镜与机位构图 | 机位、焦段、构图、运动方案 | [查看](skills/rika-camera-direction/SKILL.md) | [ZIP](downloads/rika-camera-direction.zip) |
| 真人 Vlog 短片生成 | 自然生活感的分镜和提示词 | [查看](skills/rika-natural-vlog/SKILL.md) | [ZIP](downloads/rika-natural-vlog.zip) |
| 高燃打戏设计 | 动作节拍与空间调度 | [查看](skills/rika-action-choreography/SKILL.md) | [ZIP](downloads/rika-action-choreography.zip) |
| 皮克斯风格动画短片 | 原创三维角色、故事与分镜 | [查看](skills/rika-3d-animation-short/SKILL.md) | [ZIP](downloads/rika-3d-animation-short.zip) |

## 口播与商品短剧

| Skill | 用途 | 源码 | 下载 |
| --- | --- | --- | --- |
| 短视频带货口播 | 基于真实卖点的口播文案 | [查看](skills/rika-product-talk/SKILL.md) | [ZIP](downloads/rika-product-talk.zip) |
| 宫斗商品短剧 | 商品卖点与原创宫廷剧情 | [查看](skills/rika-palace-product-drama/SKILL.md) | [ZIP](downloads/rika-palace-product-drama.zip) |

## 电商图片设计

| Skill | 用途 | 源码 | 下载 |
| --- | --- | --- | --- |
| 电商商品套图视觉生成 | 商品主图、场景、细节套图 | [查看](skills/rika-product-image-set/SKILL.md) | [ZIP](downloads/rika-product-image-set.zip) |

## 安装

[下载全部 7 项](downloads/rika-creative-skills.zip)，解压后将需要的 `rika-...` 文件夹复制到 `~/.codex/skills/`。保留文件夹中的 `SKILL.md`、`agents/` 和 `references/`。已有同名目录时先备份。

下一条消息可使用 `$rika-camera-direction` 等名称调用，或直接描述对应任务。列表未刷新时重新打开 Codex。详情见 [INSTALL.md](INSTALL.md)。

也可以把本仓库地址和所需 Skill 名称交给 Codex，让它按 `skills/` 下的路径安装。

## 来源与使用范围

参考 [VibePaper Skill 广场](https://vibepaper-ai.com/skills)公开功能说明，为 Rika 独立编写的 Codex 本地适配版，**不是 VibePaper 官方导出包**，未包含平台隐藏指令、账号凭据或聊天记录。

方案、文案和提示词可直接由 Codex 使用；实际图片与视频生成取决于当前工具、授权和额度。视频参考规则已随包携带，用户本次要求和项目规则优先。

此仓库仅用于分类保存、下载和版本管理，不发布为网站，不修改个人主页。

## 重新打包

```sh
python3 scripts/package-creative-skills.py
```

`downloads/checksums.json` 记录各 ZIP 文件的 SHA-256。
