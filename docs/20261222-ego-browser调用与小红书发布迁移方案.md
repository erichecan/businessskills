# ego(lite) 调用方法与小红书发布迁移方案

更新时间：2026-12-22（America/Toronto）

## 目标

把本地 ego(lite) 用作小红书**发布阶段**的浏览器后端，保持采集与内容生成流程不变。当前工作树已加入模块化发布入口的 Ego 分派和预填/提交流程；CDP 仍是默认后端。代码尚未提交，部署定时任务前仍需完成单篇端到端验证。

小红书采集仍按现有规定走 opencli / MediaCrawler；这份方案不改采集浏览器、采集账号或搜索路径。

## 已验证的 Ego 调用方式

本机安装后，命令行入口是 `ego-browser`。先读安装版本对应的 API：

```bash
ego-browser skill
ego-browser nodejs -e 'console.log("ego-browser ready")'
```

一个最小只读网页任务：

```bash
ego-browser nodejs -e '
const task = await createTaskSpace("xhs publish probe");
const page = await task.newPage();
await page.goto("https://creator.xiaohongshu.com/publish/publish?from=menu&target=image", {timeout: 60000});
await page.waitForFunction(() => document.readyState === "complete", undefined, {timeout: 30000});
console.log(JSON.stringify({url: await page.url(), title: await page.title(), snapshot: await page.snapshot({scope: "full_page"})}));
'
```

### 运行约定

- Ego 的脚本在 Node.js 环境运行，不是 Playwright；不要导入 Playwright，也不要额外启动 Chromium。
- `createTaskSpace()` 建立一个任务空间，`task.newPage()` 新建普通网页标签。若默认页是扩展接管的 Tab Out 首页，不要导航该页，改用 `newPage()`。
- 每次只对当前观察到的页面元素操作；页面变化后重新 snapshot 或回读 DOM，再进行下一步。
- 文件上传用 `await page.setInputFiles(selector, [absolutePath])`。上传后必须等平台完成状态，不要以“文件已选择”当成上传成功。
- 输入框优先用 `page.fill()`；富文本编辑器按平台实际组件调用，并从提交字段回读内容。
- 需要等待时用已观察到的条件，例如 `waitForFunction()` / `waitForSelector()`；不要用固定 sleep 猜页面是否完成。
- 一个任务结束后，用新一轮 Node 调用 `useTaskSpace(name)`，再调用 `task.finish({keep: []})` 关闭任务标签。若要把待核对页面交给用户，明确保留结果页。
- 不读取、打印或写入 cookie、密码、local storage 等凭据；不要清理 Ego 全局浏览器数据。

## Python 流水线如何调用

Ximalaya 项目已做过一版本地集成，代码位置可供参考：

- `ximalaya/src/ego_publish.py`：从 Python 调用 ego-browser、构造 Node 脚本、读取结果标记。
- `ximalaya/src/publish.py`：将 probe、登录检查、预填、正式发布分派给 Ego 后端。
- `ximalaya/src/publication_reconcile.py`：发布回读不确定时，从平台定时列表只读对账。

通用 Python 包装原则：

1. `shutil.which("ego-browser")` 查找命令；launchd 环境中 PATH 不完整时，再查当前用户的 `~/.local/bin/ego-browser`，或将真实路径写入非秘密配置。
2. 用 `subprocess.run([binary, "nodejs", "-e", script], capture_output=True, text=True, timeout=...)`。不要用 shell 拼命令，不要把内容、账号资料放进环境变量。
3. 把每次任务输入用 `json.dumps(..., ensure_ascii=False)` 注入脚本。输出单独 JSON 结果，并加固定 marker，例如 `__XHS_EGO_RESULT__`，Python 从 stdout 与 stderr 合并流中解析 marker 后的 JSON 对象。
4. Node 脚本只返回必要证据：`ok`、当前 URL、目标账号显示名、标题、图卡数量、正文长度、排期、发布状态和链接。不要返回整页敏感内容。
5. `published` 与 `confirmed` 分开：点过提交按钮但没回读到结果时，`published=true, confirmed=false`，台账进入“已点未确认”，后续先对账，不能自动重发。
6. 设置有限超时；遇登录、扫码、验证码或账号身份不匹配就停下并交还用户，不猜账号、不绕过验证。

## 小红书当前实现及调用方法

当前工作树中的模块化发布路径：

- `scripts/xhs_pipeline/publish.py::publish_package()` 根据 `XHS_PUBLISH_BROWSER=cdp|ego` 选择后端；未设置时默认 `cdp`。
- `scripts/xhs_pipeline/ego_browser.py` 调用 ego-browser。预填时建立任务空间并保留编辑页；正式提交时找回同一任务空间中的编辑页。
- `scripts/xhs_pipeline/browser.py` 的 `browser-login` 命令会在 Ego 打开创作中心，供用户扫码登录并核验账号。
- `cdp` 继续使用 `PipelineCDP` 和原排期流程。
- `scripts/xhs-publish/auto_publish.py` 是旧发布入口；`scripts/xhs-publish/com.eric.xhspublish.plist` 目前以 `--full-auto` 运行旧入口，尚未切到 Ego。

### 登录

```bash
python scripts/xhs_pipeline/cli.py browser-login --pipeline postory-xhs
```

在 Ego 窗口扫码后，人工确认创作中心登录的是预期账号。登录态由 Ego 管理；调用方不读取或复制 cookie。

### 预填并人工检查

```bash
XHS_PUBLISH_BROWSER=ego python scripts/xhs_pipeline/cli.py publish \
  --pipeline postory-xhs \
  --package /绝对路径/稿件包 \
  --account-label '创作者显示名' \
  --at '2026-12-30 20:00'
```

未传 `--submit-scheduled` 时，只上传图卡并填入标题、正文，回读后保留 Ego 编辑页；不会点击定时发布。首次迁移应先用这一步检查账号、图片数量、标题和正文，再在 Ego 页面手动设置并核对北京时间排期。

### 正式提交

确认同一个编辑页的内容及排期后，再对同一稿件包显式提交：

```bash
XHS_PUBLISH_BROWSER=ego python scripts/xhs_pipeline/cli.py publish \
  --pipeline postory-xhs \
  --package /绝对路径/稿件包 \
  --account-label '创作者显示名' \
  --at '2026-12-30 20:00' \
  --submit-scheduled
```

提交分支会从保留的 Ego 编辑页核对账号、标题、卡片数量、正文、定时开关及页面中的目标时间；字段不匹配会停止。点击后若平台页面未能完整回读，结果标为 `submitted_unconfirmed`，先只读对账，不要再次提交。已有 `scheduled` 或 `submitted_unconfirmed` 记录时，发布入口会拒绝重复提交。

`XHS_PUBLISH_BROWSER=cdp` 或省略环境变量可回到 CDP。默认值仍为 `cdp`；不要把旧 LaunchAgent 视为已切换到 Ego。采集仍使用公开来源 RSS/网页流程；不改 opencli、MediaCrawler 和其它 pipeline。

## 分阶段迁移计划

### 阶段 0：环境与账号登录

- 在 Ego 完成 onboarding。不要假设 Ego 与原 Chromium 共用或同步登录态。
- 在 Ego 中人工确认主站和创作中心账号均为预期账号；若需扫码，由用户完成。
- 记录 `ego-browser` 的绝对路径，并确认本机用户会话可启动 Ego。

### 阶段 1：Ego 预填验证

- 选一个已通过现有闸门、已有人工审批记录的真实 package，运行上方预填命令。
- 复用现有 package 校验、标题字数、卡片路径、图片数量 / 格式 / 大小和账号标签核验。
- 用 Ego 上传图卡，等每张图都不在 uploading / failed 状态后再填标题和正文。
- 逐项回读：标题完全一致、正文长度合理、卡片数量正确、图片顺序一致、账号标签正确。
- 只预填，保留页面给用户检查；脚本在提交前会回读账号、标题、正文和图卡状态。
- 注意：图卡上传会在平台创建编辑状态或草稿，属于外部写入；应使用经用户选择的 package，并避免重试时重复上传。若已有编辑页，按标题 / 包 ID / 卡片数核对后复用或停止。

### 阶段 2：定时控件验证

- 继续使用小红书现有的北京时间计算和 `next_slot()`，不能直接照搬 Ximalaya 的本地时区转换。
- 在 Ego 中设置一个未来时段，回读页面显示的日期、时间、时区和定时开关。
- 不点击最终提交；确认编辑器仍停留在同一条笔记，且未误变成立即发布。
- 若 Ego 的 date picker 只接受可信用户手势，不用未经验证的 JS click 绕过；保留用户手动选择或回到 CDP 后端。

### 阶段 3：单篇正式验证

- 只有 package approval、账号标签、闸门、排期和页面字段全部回读正确，且当次调用明确带 `--submit-scheduled` 时，才点击最终定时提交。
- 提交后去创作中心「笔记管理」回读准确标题、定时状态、北京时间和笔记链接。
- 将确认结果写入 package 的 `publish-result.json` 与现有发布日志；未确认时写入防重复状态，等待只读对账。
- 第一次验证只运行一个 package；不要直接把 `DAILY_QUOTA` 全部切到新后端。

### 阶段 4：定时任务迁移

- 先让模块化 pipeline 的手动调用完成真实单篇发布及平台列表对账，再单独审查 LaunchAgent。
- 确认 launchd 的 PATH / Ego 绝对路径、GUI 用户会话、Ego 已登录态、同一时区、日志路径、超时、锁和任务互斥。
- 先在独立 plist label 或配置开关下运行；不要直接改掉旧 `com.eric.xhspublish` 的 `--full-auto` 入口。
- 观察至少一个完整排期周期后，再决定旧 CDP 任务是否停用。旧任务与 Ego 不得并发发布同一 package。

## 回滚与停止条件

出现下列任一情况，停止 Ego 发布并切回现有 `cdp` 后端：

- 账号显示名不匹配，或页面出现登录 / 验证 / 验证码。
- 上传图卡数量、顺序、标题、正文、北京时间排期任一回读不一致。
- 预填成功但平台列表无法确认最终结果。
- LaunchAgent 无法启动 Ego、运行在错误用户会话，或与手动任务争用浏览器。
- 页面改版导致选择器不唯一、元素被遮挡，或账号身份无法证实。

回滚只切换后端配置并恢复旧任务；保留平台已创建的 package / 草稿记录和本地发布日志用于人工核对。对状态不确定的条目先查平台，不自动重复提交。

## 本地验收清单

- [ ] `ego-browser skill` 在发布进程的用户环境可运行。
- [ ] Ego 显示的创作者账号标签与调用参数精确一致。
- [ ] 只读 probe 不上传文件、不提交内容。
- [ ] 预填的图卡数、标题、正文回读和 package 相符。
- [ ] 排期时间按北京时间计算并与页面回读一致。
- [ ] 未带 `--submit-scheduled` 时不会点击最终提交。
- [ ] 带确认提交后，从笔记管理页读到标题、定时状态、时间和链接。
- [ ] 发布超时进入防重复对账状态，不被下一轮当作未发布稿重发。
- [ ] CDP 后端仍可通过配置回滚。
- [ ] launchd 的单篇运行与浏览器会话验证完成后，才扩到日常批量。

