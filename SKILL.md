---
name: douyin-interest-card-starter
description: 安装并开始使用抖音官方 interest-card-cli；当用户要用 AI Agent 新建、拉取或修改抖音兴趣卡时使用。安装后以官方 CLI 返回的入口 Skill 为准。
---

# 抖音兴趣卡 CLI 入门

本 Skill 帮助 AI Agent 接入抖音官方 `interest-card-cli`，随后把制作工作交给 CLI 安装的官方 Skill。它不替代官方规范，也不代表抖音官方。

## 先核对当前指南

打开[抖音官方安装指南](https://lf3-static.bytednsdoc.com/obj/eden-cn/nuptubqnuhbo/interest-card-cli-installation-guide.md)，以其中当前的安装命令、环境要求和登录流程为准。首次使用兴趣卡还要让创作者用实名抖音账号进入[创作者中心 AI 工坊](https://creator.douyin.com/)。不要要求 Cookie、密码或验证码。

## 安装和登录

1. 检查 Node.js 是否满足官方指南要求。按指南安装 CLI 和它配套的官方 Skill；命令返回 `ok: true` 才算成功。
2. 保存安装结果中的 `data.entrySkill`，直接读取这个文件。之后的创建、代码修改、预览和发布规则以该官方 Skill 为准。
3. 执行 `interest-card-cli login --json`。若返回授权链接，把 `data.userMessage` 原文交给创作者，让他在浏览器确认；若返回二维码，把 `data.qrImagePath` 对应原图交给创作者。按回执中的有效期等待，不擅自读取登录态或代替用户确认。
4. 登录成功后执行 `interest-card-cli upgrade --check --json`。发现更新时按官方 Skill 的升级流程处理，不自行猜测版本号。

## 开始制作

- **已有项目：** 用户给了项目链接或 ID，就按官方 Skill `pull` 到新的本地目录；没指定项目时先 `interest-card-cli list --json`，请用户从真实列表选一张。
- **新项目：** 按官方 Skill 的「新建一张卡」流程创建空项目、拉到本地、改名，再制作卡面和落地页。不要把本地普通文件夹误当成已在抖音创建的项目。
- **修改与验证：** 本地工程与平台沙箱是两处。修改后按官方 Skill `push`，再 `verify`，在沙箱分别检查卡面和落地页。预览结果不能冒充抖音 App 真机结果。
- **提交：** 提审、撤回等会改变线上状态的操作，先核对项目、版本与发布信息，并取得创作者对该次操作的明确授权。提交成功只代表进入审核，以上线状态为准。

向创作者汇报时，附实际项目链接、已完成的验证和仍未核对的部分。遇到 CLI 输出与本 Skill 不一致，按当前官方指南和安装后的官方 Skill 执行。
