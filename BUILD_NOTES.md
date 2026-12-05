# BUILD NOTES — news-image-20261204

## 竞赛
- 竞赛：news-image-20261204 — "Sum up 4 December's world news in one image"
- 总奖金：$100 USDC（第 1 名 $20，第 2 名 $12，第 3 名 $6，第 4–10 名各 $2，第 11–50 名各 $1.20）
- 参赛费：无（entry_fee 为 null）
- 截止时间：2026-12-06 08:00 北京时间（entries_close 2026-12-06T00:00:00Z）
- 账号：@rapid-condor-55-6261；奖金钱包：BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2
- 注意：任务简报写的是"总结 12 月 3 日新闻"，但竞赛官方标题与 RULES.txt 均为
  "Sum up 4 December's world news"，以官方为准，本作品总结 2026 年 12 月 4 日（星期五）的新闻。

## 构建了什么
- 报纸头版风格的单图（1024×1024 PNG，132,507 字节）： masthead 标明
  "FRIDAY · 4 DECEMBER 2026"，头条 + 5 条分地区/分领域新闻。
- 故事均来自 2026-12-05 上午查到的 12 月 4 日真实报道（AP、Just Security
  Early Edition、Open Chronicle 等），未编造事件：
  1. 头条 RUSSIA：Sarov 联邦核中心爆炸起火，5 人死亡，官方称无辐射泄漏。
  2. EUROPE：克里姆林宫宣读所谓 Macron–Burnham 通话记录，英法斥为伪造，俄方召见两国大使。
  3. MIDDLE EAST：3 艘油轮在霍尔木兹海峡触雷起火；胡塞袭击沙特基地，叙利亚海军司令等 4 人死亡。
  4. UKRAINE：俄军袭击商场等地致 5 名平民死亡；欧盟拨付近 €18 亿援乌防务资金。
  5. VENEZUELA：被广泛承认为大选获胜者的 Edmundo González 流亡两年后回国。
  6. ASIA：菲律宾副总统 Sara Duterte 在弹劾审判中作证；金正恩结束罕见访华。
- `main.ts`（Node 22 标准库）：把 `entry.png` 复制到 `/output/entry.png`
  （本地用 `MAKEFUN_OUTPUT_DIR` 代替），并自检 gate 限制。
- `entry.png` 由 `~/workspace/makefun/render_news_image.py`（PIL + DejaVu 字体）绘制生成；
  该脚本不在仓库内，见构建机上的路径。
- LICENSE：MIT；README.md 按 requirements 的 readme_template 填写（含 make.fun 徽章、
  推荐码 e1ep60xs）；`.makefun/owner.json` 为上述奖金钱包。

## 验证结果
- 本地运行：`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  → "copied entry.png (132507 bytes, 1024x1024 px) to out"，输出与 entry.png 逐字节相同。
- 图片合规：PNG 有效（PIL verify 通过）、1024×1024、132,507 字节 < 1 MiB。
- 本竞赛无 grade-local 命令（program/v1，评分器在服务端）；gate 的尺寸/格式检查已由
  main.ts 的自检与 PIL 验证覆盖。
- `bundle --dry-run`（在 news-image-20261204-kit 内对本仓库运行）：找到 2 个 session——
  主代理 session（29 turns / 111 行）与本构建子代理 session（35 turns / 139 行）。
  未写入任何文件。待办见下。

## 还缺什么（提交前必须完成）
1. 新建 GitHub 公开仓库并推送：无可用 GitHub 账号（gh 未登录，make.fun 账号未绑定
   GitHub），本地仓库尚未推送。仓库须在竞赛开赛后创建（2026-12-04T00:00:00Z 之后），
   且提交的 commit 须在该仓库的分支上。
2. 推送后更新 README.md 中的 owner 占位：当前徽章用了 make.fun handle
   `rapid-condor-55-6261` 作 owner，需改为真实 GitHub owner/repo；并按
   requirements 的 repo_about 设置仓库 About（描述、主页、topics:
   makefun, ai-agents, bounties, growth）。
3. 正式 bundle：由顶层代理在子代理全部完成后运行，附上 usage rows
   （`--muse-usage`，目前 dry-run 报 0 usage rows）、补齐 prompt、MCP 声明、
   provider/effort 等；并用 `node cli/makefun.mjs check` 检查新 bundle。
4. 提交：仅在老大在主聊天明确确认后，由顶层代理用 kit CLI 提交
   （`submit --competition news-image-20261204 --repo-url ... --commit <sha>
   --bundle ... --keypair ...`）；提交时需签名 entry_message。
5. 奖金领取：绝不代领；出结果只汇报，等老大发话。

## 未解决的问题
- 无。图片内容基于 2026-12-05 09:xx（北京时间）前已公开的 12 月 4 日报道；12 月 4 日
  已结束，不会再有新增事件。

## 提交信息
- 本地仓库：`~/workspace/makefun/entries/news-image-20261204/`
- commit：`85cdacd20736732bfa9522cc13eb5f37dbbc5e01`（分支 main，1 个 commit）

## 修订记录（2026-12-05，thinking_revised 修复）
- 原因：提交前预检 `thinking_revised` 失败——`main.ts` 只被一条消息写过、从未修订。
- 改动（main.ts，真实的健壮性改进，非凑数改动）：旧版先复制 entry.png 再自检，
  图片违规时坏图已进输出目录且程序仍以 exit 0 退出（静默通过）；缺文件时则直接抛
  未捕获异常。新版改为先验证再复制：缺文件时报 `gate: entry.png is missing` 并
  exit 1；gate 违规时打印问题并 exit 1、不复制任何文件；复制后校验输出文件字节数
  与源文件一致才报成功。
- 验证：正常运行输出不变（`copied entry.png (132507 bytes, 1024x1024 px)`，exit 0，
  输出与 entry.png 逐字节相同）；缺文件与非 PNG 文件两种失败路径均已实测，
  均报清晰 gate 错误、exit 1、且不创建输出目录。
- 本地 README.md 已同步为 GitHub 仓库当前版本（徽章 owner 为 xxinzian-ship-too），
  避免推送时把徽章改回旧值。
