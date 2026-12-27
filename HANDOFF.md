# Handoff — SillyTavern Bug-Fix Sprint

## 现状
- 仓库：`C:\SillyTavern\SillyTavern`，分支 `release`（原 `release` 上已有 1 个本地未提交的 commit）
- origin：`https://github.com/SillyTavern/SillyTavern.git`，未配置 `myfork`
- 5 个 bug 的修复均已应用到工作树，未提交

## 已应用的修复（6 个文件，+125/-7）
1. #5697 Vector Storage 空输入：`public/scripts/extensions/vectors/index.js` — `getAdditionalArgs` 在 `items` 为空时直接返回，避免向 KoboldCPP 发 `{"input": []}`
2. #5870 `{{if myvar}}` 不解析：`public/scripts/macros/definitions/core-macros.js` — `{{if}}` 宏新增 plain 变量名解析（优先 local 再 global）
3. #5756 卡牌导入覆盖：`src/endpoints/characters.js`（后端 409 + `overwrite` 字段）+ `public/script.js`（前端确认对话框）
4. #5793 图片生成反向代理：`src/endpoints/openai.js` — `generate-image` 支持 `reverse_proxy`
5. #5787 代理绕过通配符/CIDR：`src/request-proxy.js` — 自定义 `getProxyForUrl`，支持 `*.suffix`、`*`、`192.168.*.*`、`192.168.0.0/16`

## 下一步
- 运行 `npx eslint`（本地 eslint 插件缺失，已改用 `node --check` 语法校验全部通过）
- `git add` 6 个文件并提交
- 配置 `myfork` 并 push，再开/更新 PR #6568（base `staging`）

## 备注
- ESLint v8 本地未安装 `eslint-plugin-jsdoc`，无法运行完整 lint；Jest 测试因 ESM/transform 配置问题无法直接运行，与本次改动无关。
- 用户偏好 Git Bash 操作。
