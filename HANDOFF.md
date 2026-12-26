# HANDOFF.md — SillyTavern 问题修复

## 活跃任务
- 标题：修复 multi-swipe 推理内容共享/丢失 bug（openai.js FIXME #3229）
- 当前状态：已完成：openai.js multi-swipe reasoning 数组化修复，eslint 通过
- 下一步动作：修改 public/scripts/openai.js 的 state.reasoning 为按 swipe 索引的数组，同步调整消费者 public/scripts/extensions/connection-manager/index.js，eslint 验证，commit/push 到 myfork，创建 PR 到 upstream staging

## 用户偏好（全局）
- 所有操作默认使用 Git Bash（命令行 git/eslint），不走 GUI
- 只修有实际影响/真正 bug 的 issue，跳过功能需求（如 #6557 SerpWiz）
- PR 基准分支为 staging（非 release）
- 远程：myfork → NIMASILE701/SillyTavern（push），origin → SillyTavern/SillyTavern
- 仓库路径：C:\Users\Administrator\Documents\聊天\SillyTavern
- 验证：npx eslint <file> 必须通过；无专门测试脚本

## 候选待修复列表（TODO/FIXME/HACK 扫描结果）
1. public/scripts/openai.js:3229 — multi-swipe state.reasoning 共享字符串导致推理内容泄露/丢失（正在处理，高影响）
2. public/scripts/openai.js:2730 — HACK 过滤 null/非对象消息（低优先级，已防御性处理）
3. public/scripts/slash-commands.js:267 — FIXME API 不在 map 中
4. public/scripts/openai.js:6609 — xAI /models 不返回 modality 信息

## 已完成（本轮之前）
- #6197 Prompt Itemization presetName per swipe（PR #4，已合并）
- #6300 World Info cache reload（PR #5，已合并）

## 约束
- 不提交无关重构；保持改动最小且聚焦
- 每个文件修改后必须过 eslint
