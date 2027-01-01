# AStockMA20 第二阶段隔离内存优化
# 独立生产部署审批与灰度方案

- 编制时间：2027-01-01 15:30（Asia/Shanghai）
- 文档状态：**PENDING_APPROVAL（方案待审批；已按独立审查 R1–R5 及补充意见修订；未获批，未部署，未修改生产，未运行生产任务）**
- 生产根目录：`C:\Users\西早\AStockMA20`
- 冻结优化副本：`C:\Users\西早\AStockMA20_DQI_LAB\MEMORY_OPT_PHASE2\runs\optimized`
- 本方案新工作目录：`C:\Users\西早\AStockMA20_DQI_LAB\PHASE2_PROD_DEPLOYMENT`
- 已知验收基线：第二阶段状态为 `PASS_WITH_EVIDENCE_LIMITATION`；隔离候选代码冻结；`amount_history.csv`、V1/V2 XLSX 疑点已关闭；`OBS-20270101-LOGDIR-01` 保持 `OPEN`。

---

## 0. 审批摘要

1. 本次建议**只替换已验收的 7 个源码文件**，不修改任何计划任务、配置、数据库、策略规则或通知模板。
2. 7 个文件必须作为**一个不可拆分的变更包**一次部署。原因是文件间存在调用依赖，且隔离阶段未验证过“部分优化 + 部分基线”的混合组合。
3. “灰度”按**任务链时序**推进，而不是按文件分批：先看 16:30 主选股与 17:40 兜底，再看 18:10/20:30 鱼头任务，再看 19:30/21:00 统一日报与 21:15 自检；连续两个交易日全部达标后提交灰度报告，等待用户确认收口。
4. 建议部署窗口：**2027-01-04 21:30 以后至 2027-01-05 09:00 前**。必须先让 `AStock-ForwardSample-FirstCapture-20270104` 在 2027-01-04 18:20:20 按基线代码成功完成第一次前向样本采集，核验采集产物、时间戳和完整性，并完成原定 20:35 只读漂移复核。若首采失败或证据不完整，当晚自动取消部署且**不自动顺延**；不补跑首采、不修改首采任务和 `forward_samples`。后续如需重新建立前向样本条件，必须另行形成方案并取得授权。仅当首采成功、但其他部署条件或窗口未满足时，才允许另行批准顺延并重新核验全部动态门槛。
5. 部署期间生产任务将按原计划继续运行，19:30 统一日报和 21:15 链路自检可能按正常规则发信。**本方案不包含暂停、禁用或修改任何计划任务，也不包含失败时临时阻断 19:30 发信的应急授权；该事项不纳入本次申请。** 若发生硬失败，执行方只回滚 7 个文件并报告，不能阻止既有 19:30 任务继续运行；该残余风险已明确登记。

### 0.1 只读核查结论与运行观察

截至 2027-01-01 15:26 的只读核查：

- 7 个生产目标文件的当前 SHA256 全部等于第二阶段基线值。
- 7 个冻结优化副本文件的当前 SHA256 全部等于 `evidence\changed_files.json` 中的 optimized 值。
- `output\.prep_v2.lock` 不存在；相关 8 个计划任务均存在且处于 Ready。第二阶段终检记录中的 22 个任务 XML 一致性结论保留；本轮只读核查未修改任何任务。
- 未发现 7 个目标文件或冻结优化文件与既有记录不一致。以下为只读发现的现有运行观察，**只记录，不修复**：

| 观察项 | 只读证据 | 对本次部署的意义 |
| --- | --- | --- |
| 批处理入口会吞掉退出码 | `4-每日自动.bat` 末尾为 `echo`，`12-鱼头评分邮件.bat` 末尾为 `echo ... (exit %errorlevel%)`；`11-兜底检查.bat` 末尾也是 `echo`。因此计划任务 `LastTaskResult=0` 不能单独证明内部 Python 步骤成功。 | 验收必须看日志、状态 JSON 和产物日期，不能只看任务调度器结果。 |
| 17:40 兜底会复跑 V2 | 2026-12-31 17:40 `run.log` 显示健康检查发现 V2 输入快照缺失后执行了 `main.py daily --variant v2`。 | 灰度日 V2 可能执行两次；两次都由优化代码产生时都要检查一致性和内存。 |
| 盘中盯盘日志有既有编码异常 | `watch.log` 反复出现 `UnicodeEncodeError: 'gbk' codec can't encode character '\u2022'`，位置为 `tools\watch.py` 第 195 行；任务最后一次运行 2027-01-01 15:00，`LastTaskResult=0`。`watch.py` 不导入本次 7 个文件。 | 既有缺陷，不纳入本次变更，不修复，不能把其存在归因于内存优化，也不能宣称盘中提醒恢复。 |
| 首次前向样本采集尚未运行 | `AStock-ForwardSample-FirstCapture-20270104` 的 `LastRunTime=1999-11-30`、`LastTaskResult=267011`、`NextRunTime=2027-01-04 18:20:20`。 | 属于受保护首采时点；推荐部署窗口放在其完成之后。 |
| `scheduled_send.py` 的 `LOG_DIR` 观察项仍开放 | `OBS-20270101-LOGDIR-01` 状态为 `OPEN`。当前 `v1_daily_picker_review_reason_opt\schedule_logs` 存在并正常写入，但本方案不修复、不修改该脚本。 | 保持 `OPEN`，不得并入本次部署。 |

---

## 1. 部署范围与版本指纹

### 1.1 唯一允许替换的 7 个文件

| 相对路径 | 生产当前大小 | 生产当前 SHA256（baseline） | 冻结优化版大小 | 优化版 SHA256（目标） | 改动摘要 |
| --- | ---: | --- | ---: | --- | --- |
| `quant\akshare_data.py` | 10,666 B | `B7A2FDC4172F3C9C91A798B652D71655455766E65FF7FCB58C06DA52D42B70E0` | 12,710 B | `583DC59D65C30E47EF9DF9ABDACBD129C8D694FACA52A04BD39C094472DDB055` | 指定读取 dtype；释放 frames；`copy=False`；新增逐股流式 `iter_market_groups()` |
| `quant\indicators.py` | 4,655 B | `F2122C9DE2CAD9601D4ABC0207F25835BDF138A9F5BD52EFE4C62CFF1696C5BE` | 4,878 B | `EDB2E78467B3A4114598D64873C63990D84A1AADC4435AF7C9B2B35DA435D75A` | `prepare_market_data` 增加 `copy` 开关；跳过重复转换和重复 astype |
| `quant\selector.py` | 5,516 B | `EA70BA09FB92E254CA15E90607E412BE6F207A1458FF39EC1B5734639BEAAB89` | 5,681 B | `8A86A24C13EB5B13597B012B8063A9A87221193A973207E83D013302EA3F5A17` | 指定交易日时逐股计算后只保留目标日行；`trade_date=None` 保留原路径 |
| `tools\fish_head_oos.py` | 7,844 B | `F52B6010C778EC0A1D086743413757D986EC6BF197B8399B09294BB649CBD2BA` | 8,437 B | `6153EEB57E38B0247EAF4B5D5F611EB1DE78B88920B9E6A0D199FBBD15A2A9A4` | 拆出 `load_code2ind()` 和 `aggregate_breadth_industry()`；breadth 转 float32 |
| `tools\fish_head_research.py` | 16,170 B | `E4A573EA426F5E214D752BA94BAEA542188D75D6FF0ED38C89F434B0EDF53FB4` | 19,268 B | `65142ACBFBD99510C244C14F6284A5C755477B307FECF5684B583591A745C4F9` | 新增流式分组面板、日期窗口面板；拼接前释放原始 market |
| `tools\fish_pick_today.py` | 12,006 B | `01015D49B95F9D3021D3A7421463CB15697855C11B48983C0D68495108E6C17A` | 13,009 B | `5A1B5882A95F3B6B334C31AA7BEC5674EBCD6DB70A8301F0E8072786D997416D` | `build_today()` 逐股流式筛选目标日/最后日期行，过滤排序逻辑未改 |
| `tools\fish_score.py` | 39,102 B | `AE8796DB245DCC9F5058561F17035B16836D750FFB21A70BEAE2390701894B73` | 38,859 B | `37B3C04DF2CC91B5182D482F71AB613320CFF89A9AC946F21ECEE9F752AF917F` | 评分只取最近 26 交易日窗口；行业映射改为 `load_code2ind()`；评分公式未改 |

部署源文件只能来自冻结目录 `MEMORY_OPT_PHASE2\runs\optimized\`，不得重新打包、修改格式、改换行或重新生成。

### 1.2 部署期间必须保持不变的关联文件（静态门禁）

下列文件必须在替换前后保持 SHA256 一致；它们不属于本次替换范围：

| 相对路径 | 当前 SHA256 |
| --- | --- |
| `main.py` | `D54F9029CE1DD1A11D771F18F35B30400D548A70C8714F7619ABC0B843DAC89F` |
| `tools\run_fish_daily.py` | `195E8DCBCE613D42A82306916B3E149C24FA4014B4750773827D32A422322D9F` |
| `tools\send_unified_daily.py` | `CF927C42E725D871B1E69C33CEA197A5B46389769996B1FD98CA579C3E235821` |
| `tools\prep_v2_inputs.py` | `303C066CF19B9D298ECD62D2B658E80210C1BC743886BE9BAE385F454B450716` |
| `tools\healthcheck.py` | `76DA241436820133E26823C0264A7A460518DBFF3173A0DF0BBC6D1E96A1B511` |
| `v1_daily_picker_review_reason_opt\code\scheduled_send.py` | `1B335E5F07CB2C68EDD57F68440691401CC137E3F8297E17E1F8B92F05DEC354` |
| `v1_daily_picker_review_reason_opt\run_scheduled_brief.cmd` | `1C461238B113C2A220B5ECA165DEB41E4731BAF78FB320D07731A02B70B29C0E` |
| `4-每日自动.bat` | `72428364389C6F2A6C0C3531FF5CCBB513550DA4D2F1221FBFDDE471C551F4F0` |
| `11-兜底检查.bat` | `5ACCE36FEC6821311CAB497EB9DADBCC884F163F9A07076FAD390B76E721FCFE` |
| `12-鱼头评分邮件.bat` | `58DA1B1FD7494B9EB268DE1BE00BF1FD406EF94F84B60E2F2ED45F8E859E6EC7` |

### 1.3 明确不纳入本方案

- 不修改计划任务、触发时间、批处理入口；不修改 `main.py`、`scheduled_send.py`、`notify.py`、`send_unified_daily.py` 及其他未列出的源码。
- 不修改 `config.py`、阈值、评分权重、过滤条件和排序规则；不回填 `in_v2_brief`；不运行 BRIEF 评估。
- 不修改 `LOG_DIR`、`OBS-20270101-LOGDIR-01`、`tools\watch.py`、`tools\fish_score_mail.py`；不修复既有盯盘编码错误。
- 不触碰第一阶段归档文件、原交付 ZIP、原日志、原哈希清单、DQI V0.2.19 P0、DQI P1、第三阶段、`POST_HOC_EXPERIMENT_01\forward_samples`。
- 不修改生产数据库或用生产数据做回测训练；不新增外部 API、数据源或邮件接收人；不发送独立鱼头邮件。

---

## 2. 部署窗口与前置检查

### 2.1 建议窗口

- **最早窗口：2027-01-04 21:30 之后至 2027-01-05 09:00 前**。
- 前置硬条件：`AStock-ForwardSample-FirstCapture-20270104` 已于 2027-01-04 18:20:20 成功完成；其采集产物、时间戳和完整性已只读核验；原定 20:35 只读漂移复核已完成且结果通过；2027-01-04 的 19:30/21:00/21:15 任务全部结束；`forward_samples` 未被本次操作触碰。
- 若 2027-01-04 首采失败或证据不完整：当晚自动取消部署，且**不自动顺延部署**。不补跑首采、不修改原首采任务、不修改 `forward_samples`。后续若需重新建立前向样本条件，必须另行形成方案并取得相应授权。
- 若首采已成功，仅其他部署条件或时间窗口未满足：本窗口取消；只有在另行批准新的部署窗口后，才可于该窗口重新核验第 2.2 节全部动态门槛并部署，不得以旧证据跳过复核。
- 不得在 09:30–15:00、16:30–16:45、17:40–17:50、18:10–18:30、19:30–19:50、20:30–20:45、21:00–21:30 等任务运行窗口内替换文件。
- 第一个灰度交易日记为 `T`；若按上述窗口部署，则 `T=2027-01-05`，`T+1=2027-01-06`。

### 2.2 前置门禁（全部通过才可继续）

| 编号 | 检查内容 | 通过条件 | 不通过时 |
| --- | --- | --- | --- |
| P0 | 用户书面批准 | 明确批准第 9 节 A–D 项及执行窗口 | 停止，不执行任何写入 |
| P1 | 生产 7 文件指纹 | 全部等于 1.1 表 baseline SHA256 | 记录差异，停止，不修复 |
| P2 | 冻结优化副本指纹 | 全部等于 1.1 表 optimized SHA256，且等于 `changed_files.json` | 停止，不更新生产 |
| P3 | 首采与漂移复核 | 2027-01-04 18:20 首次前向样本采集成功，产物、时间戳和完整性已只读核验；20:35 只读漂移复核完成且通过；`forward_samples` 未被本次操作触碰 | 首采失败或证据不完整：当晚自动取消部署且不自动顺延，不补跑，停止；仅其他动态门槛或窗口未满足：取消本窗口，另行批准后重新核验第 2.2 节全部动态门槛 |
| P4 | 任务与锁状态 | 相关任务无 Running；`output\.prep_v2.lock` 不存在；无相关 Python 子进程 | 等待结束，禁止强行覆盖 |
| P5 | 备份完整 | 7 个生产原文件复制到独立备份目录，逐文件 SHA256 等于 baseline | 停止，不替换 |
| P6 | 恢复演练 | 在独立 `restore_drill` 目录恢复备份并验证 7 个 SHA256 等于 baseline；不写入生产、不在生产目录内产生 `__pycache__` | 停止，排查备份路径 |
| P7 | 关联文件与任务快照 | 1.2 表 10 个关联文件指纹、相关任务 XML、第一阶段受保护路径快照已记录 | 停止，先确认差异 |

---

## 3. 备份、替换与恢复验证

### 3.1 工作目录结构（获批后创建）

```text
C:\Users\西早\AStockMA20_DQI_LAB\PHASE2_PROD_DEPLOYMENT\
├─ backup\prod_7files\...          # 生产原文件逐字节备份
├─ restore_drill\                  # 备份恢复演练专用目录，不写入生产
├─ evidence\
│  ├─ pre_deploy_snapshot.json     # 7 文件、关联文件、任务 XML 指纹
│  ├─ deployment_state.json        # 部署状态日志（防止中断后误判）
│  ├─ post_deploy_hashes.json      # 替换后 7 文件 SHA256
│  └─ guard_files_after.json       # 关联文件未变证明
├─ canary\<T>\...                  # 每日运行日志、复算输出、对比结果、监控 JSON
└─ reports\                        # 灰度报告与异常记录
```

### 3.2 替换规则

1. 从 `MEMORY_OPT_PHASE2\runs\optimized\` 取源文件，只复制第 1.1 节表中 7 个文件；路径、大小和 SHA256 必须与第 1.1 节逐项一致。
2. 先备份全部 7 个生产原文件，并验证备份哈希等于第 1.1 节 baseline 值；在 `restore_drill\` 用备份副本做恢复演练并核对 7 个 SHA256。备份与演练完成前不得覆盖任何生产文件。
3. 复制前确认目标目录没有相关进程占用、`output\.prep_v2.lock` 不存在。按以下固定顺序逐个复制，每复制一个立即计算目标 SHA256；任一文件与目标值不一致，立即按第 6 节恢复全部 7 个基线文件，不得带病继续，也不得留下混合版本：
   1. `quant\indicators.py`
   2. `quant\selector.py`
   3. `quant\akshare_data.py`
   4. `tools\fish_head_oos.py`
   5. `tools\fish_head_research.py`
   6. `tools\fish_pick_today.py`
   7. `tools\fish_score.py`
4. 替换完成后进入静态门禁 G0：验证 7 个目标文件等于第 1.1 节 optimized 哈希、1.2 表关联文件等于原指纹、相关任务 XML 未变、`data\hist` 未因本次操作改变；**删除或改动任何生产文件之外的产物都不属于部署动作**。
5. 数据文件与数据库无需备份或回滚：本次没有表结构变更，也没有数据写入逻辑变更；生产行情更新仍由原计划任务正常执行。
6. 权限边界：除获批替换的 7 个生产目标文件外，所有备份、恢复演练、基线复算、监控日志和报告只能写入 `C:\Users\西早\AStockMA20_DQI_LAB\PHASE2_PROD_DEPLOYMENT\`；不改变生产目录 ACL、不创建/修改计划任务、不写入生产目录的其他文件。

### 3.3 部署中断与恢复规则

1. 部署前在 `evidence\deployment_state.json` 初始化状态，按阶段写入 `BACKUP_VERIFIED`、`REPLACING`、`REPLACED_PENDING_G0`、`ROLLBACK_TRIGGERED`、`ROLLED_BACK` 或 `ROLLBACK_FAILED`，并记录每个阶段时间戳。
2. 如发生复制进程异常、电脑重启或掉电，恢复操作前先读取状态日志并对 7 个生产目标文件逐个计算 SHA256：
   - 7 个全部等于 baseline：视为未完成替换或已完整恢复；重新执行第 2.2 节全部动态门禁后才可再次尝试。
   - 7 个全部等于 optimized：视为替换已完成；先完成 G0 静态门禁，未通过 G0 不得进入灰度。
   - 任一目标既不等于 baseline 也不等于 optimized，或 7 个文件不一致：视为混合/未知状态，立即按第 6 节从备份恢复全部 7 个文件并逐个确认等于 baseline。
3. 在确认 7 个生产文件全部处于同一已知版本前，执行方不得启动下一次生产任务验证、不得进入 G0 之后阶段，也不得手工运行生产任务。若距下一计划任务已无足够恢复窗口，应优先恢复 baseline 并报告，不得将混合版本带入下一次生产运行。
4. 若备份缺失、恢复失败或无法确认 7 个文件一致性：立即停止一切后续操作，写入 `ROLLBACK_FAILED`，保留现场并报告用户，不得用猜测文件替代备份。

---

## 4. 灰度步骤与每步验收门槛

### 4.1 灰度原则

- **不按文件拆分灰度**：7 个文件互相依赖，且没有“部分优化”的独立验证证据。任何拆分都会形成未验证组合，禁止。
- 按任务执行时序设 5 个阶段：G0 静态部署门禁 → G1 16:30 主选股 → G2 17:40 兜底与 18:10/20:30 鱼头评分 → G3 19:30/21:00 统一日报与 21:15 自检 → G4 第二个连续交易日全链路复验。
- 每个阶段必须有执行方在场检查日志与产物，并在下一计划任务开始前给出“通过 / 暂停 / 回滚”结论；无人值守时不得启动灰度日。
- 通过标准中的“基线对比”方法：在该阶段生产产物生成后，在 `PHASE2_PROD_DEPLOYMENT\canary\<T>\baseline_recheck\` 的独立目录中，使用 `MEMORY_OPT_PHASE2\baseline` 源码副本与**同一交易日生产输入快照**复算；不得修改原 `baseline`、`reference` 或生产目录。使用生产日志中记录的同一 `equity`/`cash` 参数。按第二阶段同口径比较：CSV/JSON 字节 SHA256 一致；XLSX 比较全部工作表单元格值与样式一致（不要求 ZIP 容器字节一致）。
- **同一交易日输入快照定义**：快照仅包含复算实际使用的输入，不包含当日待比较的生产输出。范围为：`data\hist\*.csv` 全部文件、`data\stock_basic.csv`、`data\industry_l1.csv`、`data\index_hs300.csv`、`data\trade_cal.csv`、T 日 18:10 鱼头任务启动前的 `output\market_regime\amount_history.csv`，以及基线代码副本（含 `config.py`）和运行参数（`trade_date=T`、`equity`、`cash`、`variant=v1/v2`）。本次基线复算对象不读取数据库；若任一复算步骤尝试读取数据库或外部网络，立即停止，判定复算无效，不临时扩大快照范围。
- **快照采集时点与隔离**：日线快照在 16:30 任务结束后采集；鱼头快照的数据文件复用日线快照并核对未被改动，`amount_history.csv` 必须在 T 日 18:10 鱼头任务启动前复制。若未能取得运行前版本，不得用生产运行后的 `amount_history.csv` 代替，应暂停复算。基线隔离目录中不得存在生产生成的 `regime_<T>.json` 或当日候选/评分文件，防止缓存或产物回流污染复算。
- **快照清单与完整性**：生成 `snapshot_manifest_<T>.json`，逐文件记录相对路径、字节数、SHA256、文件总数、采集时间（CST）和源路径；复制前后各校验一次。任一快照文件与生产实际输入不一致，或清单缺项，该次“同输入复算”无效，按第 5.3 节暂停升级处理。

### 4.2 分阶段门槛

| 阶段 | 触发与时间 | 验收通过门槛 | 不通过处理 |
| --- | --- | --- | --- |
| **G0 静态门禁** | 部署完成当晚，替换 7 文件后，未运行任何生产任务前 | 7 文件 SHA256 全部等于 optimized；10 个关联文件指纹不变；任务 XML 不变；`data\hist`、数据库、第一阶段路径、`forward_samples` 未被本次操作改动；备份哈希全部等于 baseline | 任一不符立即恢复 7 个基线文件并停止，不启动灰度 |
| **G1 主选股链** | `T` 日 16:30 `A股MA20每日收盘` 完成后（建议 17:10 前判定） | `run.log` 中无 Python Traceback；`output\daily\选股结果_<T>.csv/.xlsx` 与 `output\daily_v2\选股结果_<T>.csv/.xlsx` 均生成且日期正确；V1/V2 CSV 与基线同输入复算字节 SHA256 一致，XLSX 单元格值与样式一致；`watchpool`、`prep_v2_inputs`、`ingest_daily`、`track_daily` 均正常结束，`_track_done_<T>.txt` 存在；内存/耗时处于绿区 | 立即按第 6 节回滚；若在 17:40 前完成回滚，允许兜底任务按原计划用基线代码补跑 |
| **G2 兜底与鱼头链** | `T` 日 17:40 兜底结束；18:10 鱼头任务结束；20:30 第二次触发结束 | 17:40 如复跑 V2，产物与 16:30 及基线复算一致；18:10 `cron.log` 以 `exit 0` 结束，`鱼头模块状态_<T>.json` 为 `SCORED` 或 `EMPTY` 而非 `FAILED`，`_calculated_score_<T>.txt` 存在；候选 CSV、评分 CSV/JSON、`regime_<T>.json`、`amount_history.csv`、本地预览文件与基线同输入复算一致；`cron.log` 明确“未发送独立邮件”；20:30 命中计算 marker 并幂等跳过、退出 0；内存/耗时绿区 | 18:10 失败立即回滚，保留 FAILED 状态与日志；若 20:30 前完成基线回滚且计算 marker 未写入，20:30 按原任务自然重试；不得手工删除成功 marker 或改写产物 |
| **G3 统一日报与自检** | `T` 日 19:30、21:00、21:15 任务结束后（建议 21:30 前判定） | `SCHEDULE_RUN_<T>_1930.json` 为 `status=SENT`、`v2_ready=true`、`v2_errors=[]`；`output\push\_unified_send_result_<T>.json` 为 `status=SENT`、`holdings_ok=true`、`v2_ok=true`、`fish_ok=true`（若基线为 `fish_empty=true` 则允许空池）、`fish_attachment_error=null`、`fish_date=<T>`；附件列表完整，主题不含“鱼头降级”或验收失败字样；21:00 记录 `UNIFIED_ALREADY_SENT` 且无重复邮件；21:15 自检退出 0 且未新增 `_alert_selfcheck_<T>.txt` 或发送失败留底 | 依赖本次代码的失败立即回滚；若仅外部 SMTP/网络故障且所有产物与基线一致，记录为外部异常，暂停灰度结论并报告，不自动归责为代码问题 |
| **G4 连续稳定复验** | `T+1` 完整交易日重复 G1–G3 | `T` 与 `T+1` 两个连续交易日全部绿灯；两日产物均与同输入基线复算一致；内存/耗时均在绿区；无新增生产异常或错误通知 | 任一项不达标即回滚；通过后提交灰度报告，保持部署状态并等待用户确认收口 |

### 4.3 需要逐项留底的证据

- 每日：`pre_deploy_snapshot.json`、`post_deploy_hashes.json`、`guard_files_after.json`、7 文件哈希核验输出；
- 每次运行：计划任务时间、进程起止时间、退出码、采样最大内存（若可用则加系统峰值计数器）、耗时、日志尾部和产物哈希；
- 对比：生产产物与隔离基线复算产物的逐文件/逐列对比 JSON；
- 通知：`SCHEDULE_RUN_<T>_1930.json`、`SCHEDULE_RUN_<T>_2100.json`、`_unified_send_result_<T>.json`、自检日志与告警标记检查结果；
- 异常：出错时间线、回滚前后哈希、未修改数据/任务证明。

### 4.4 基线复算资源门禁

基线复算（尤其是全市场鱼头基线复算）必须在独立目录串行启动，不得与任何生产计划任务或其他重负载任务并发。

**启动前门槛（全部满足才启动；任一不满足则记录 `BASELINE_RECHECK_NOT_STARTED_RESOURCE` 并暂停验收，不得自行降低门槛）：**

1. 相关生产任务无 Running、`output\.prep_v2.lock` 不存在、无相关生产 `python.exe` 进程；
2. 当前系统可用物理内存 ≥ 10 GiB（10,240 MiB）；
3. 系统提交内存余量（提交上限减已提交字节）≥ 12 GiB（12,288 MiB）；
4. 距离下一计划任务有足够独立时间窗，且本次基线快照清单校验通过。

**复算运行中的中止阈值（任一触发即中止复算进程树）：**

- 基线复算进程树工作集 > 8.5 GiB（8,704 MiB），或私有内存 > 9 GiB（9,216 MiB）；
- 系统可用物理内存 < 1.5 GiB（1,536 MiB）连续 2 次采样；
- 系统提交内存余量 < 2 GiB（2,048 MiB）连续 2 次采样；
- 单条基线复算命令运行超过 300 秒。

**中止操作与故障归类：**

- 仅终止本次由验证方启动的 `baseline_recheck` 进程树并记录 PID、命令行、日志和最后采样值，保存为 `BASELINE_RECHECK_ABORTED`；不得终止生产任务进程，不得写入生产目录。
- 基线复算中止属于**验证工具资源异常**，与生产优化代码失败分开记录；它只暂停基线核验和灰度验收结论，**不单独触发生产代码回滚**。若此时生产侧同时命中第 5.3 节红线，则按生产红线独立回滚。
- 中止后不得通过放宽阈值、重复启动或跳过基线比较来推进灰度；需等待系统空闲或由用户另行决定。

---

## 5. 内存、耗时与异常监控

### 5.1 监控方式

- 在 `PHASE2_PROD_DEPLOYMENT\canary\` 下运行外部只读监控脚本，按 1–2 秒间隔采样当日相关 `python.exe` 进程树的工作集和私有字节，记录**采样最大值**；**不注入生产代码、不修改任务命令、不写生产目录**。
- 耗时以 `run.log` / `cron.log` 起止时间与实际进程起止为准；内存以外部采样 WS、Private 的采样最大值为准。若同时可取得 Windows 进程峰值计数器，则单独记录“系统峰值计数器”数值并优先用于阈值判定；报告中不得把 1–2 秒采样最大值写成绝对瞬时峰值。参考表沿用隔离阶段测量口径，灰度报告须注明实际测量口径。
- 计划任务 `LastTaskResult=0` 只作为辅助信息，不作为成功依据；必须同时核对日志、状态 JSON 和产物。
- 若某次鱼头评分命中已有缓存（`regime_<T>.json` 已存在），只记录命中耗时，不把它当作完整重建内存指标；灰度日应至少覆盖一次真实完整重建。

### 5.2 参考基线与准入/停止阈值

参考值来自第二阶段隔离测量，仅作预期参考，不是生产性能承诺：

| 任务 | 隔离优化版参考（WS / Private / 耗时） | 绿区（验收通过） | 黄区（暂停升级，人工裁定） | 红区（强制停止并回滚） |
| --- | --- | --- | --- | --- |
| `main.py daily` V1、`--variant v2` | V1：844.7 MiB / 1225.0 MiB / 54.0 s；V2：844.7 / 1225.4 / 53.7 s | WS ≤ 1024 MiB，Private ≤ 1536 MiB，耗时 ≤ 90 s | 无任何指标进入红区，但至少一项满足：WS > 1024 且 ≤ 1536 MiB；Private > 1536 且 ≤ 2048 MiB；耗时 > 90 且 ≤ 180 s | 任一满足：WS > 1536 MiB；Private > 2048 MiB；耗时 > 180 s；或触发第 5.3 节功能红线 |
| `fish_pick_today.py` | 399.2–401.1 MiB / 732.9–735.0 MiB / 103.0–110.0 s | WS ≤ 768 MiB，Private ≤ 1024 MiB，耗时 ≤ 180 s | 无任何指标进入红区，但至少一项满足：WS > 768 且 ≤ 1024 MiB；Private > 1024 且 ≤ 1280 MiB；耗时 > 180 且 ≤ 240 s | 任一满足：WS > 1024 MiB；Private > 1280 MiB；耗时 > 240 s；或触发第 5.3 节功能红线 |
| `fish_score.py --build-market`（真实重建） | 433.8–434.5 MiB / 766.7–767.8 MiB / 97.7–101.8 s | 同上 | 同上 | 同上 |

**统一颜色判定规则（对 WS、Private、耗时同时适用，不得临场解释）：**

- **整项任务绿色**：全部三个指标均处于绿色区间。
- **整项任务黄色**：没有任何指标进入红色区间，但至少一个指标进入黄色区间。
- **整项任务红色**：任意一个指标进入红色区间，或触发第 5.3 节任一功能红线。
- 区间边界互斥：绿色使用“≤ 上限”；黄色使用“> 绿色上限且 ≤ 黄色上限”；红色使用“> 红色阈值”。同一指标不会同时属于两个颜色。

### 5.3 失败判定

**强制回滚红线（任一发生即停止灰度并回滚 7 个文件）：**

1. 7 个文件中任一 SHA256 不等于目标值，或关联文件/任务 XML 被意外改动。
2. 任何受影响任务出现导入失败、语法错误、Traceback、非零退出、`MemoryError`、卡死超过该步骤最晚完成时限。
3. 任一必须产物缺失、日期错误、为空但基线非空、或与同输入基线复算不一致（CSV/JSON 字节不一致；XLSX 单元格值或样式不一致）。
4. `鱼头模块状态_<T>.json` 为 `FAILED`；或 `_unified_send_result_<T>.json` 中出现 `fish_ok=false`、`v2_ok=false`、`fish_attachment_error`、主题出现“鱼头降级”等与基线不一致的降级标记（基线本身为空池除外）。
5. 21:00 出现重复发送，或同一交易日 unified marker/发送结果异常重复写入。
6. 内存或耗时按第 5.2 节统一规则判定为整项任务红色。
7. 超出“正常任务输出白名单”的生产目录写入或数据变更，或由本次代码引起的用户可见错误（包括与基线不一致的错误邮件内容、附件或状态）。

**正常任务输出白名单与错误分类：**

- 正常任务输出白名单以部署前采集的 `pre_deploy_snapshot.json` 中记录的既有输出目录和路径为基准：仅允许当日计划任务在既定的 `data\hist`、日志（`run.log`、`watch.log`、`output\fish_score\cron.log`、`selfcheck.log`）、`output\daily`、`output\daily_v2`、`output\fish_score`、`output\fish_pick`、`output\market_regime`、`output\push`、`v1_daily_picker_review_reason_opt\schedule_logs`、`v1_daily_picker_status_opt\test_results` 及正常跟踪数据库更新范围内写入当日常规文件。白名单外任何生产写入，或对历史文件的非预期改动，均按红线处理。
- **代码引起的错误**：与本次 7 文件直接相关的运行错误、产物不一致、与基线不同的邮件内容/附件/降级状态，按红线立即回滚。
- **外部异常**：仅外部 SMTP、网络或邮箱送达异常，且代码产物、状态 JSON 与基线一致时，属于外部异常，暂停灰度结论并报告，不自动归责于本次代码，不自动回滚。
- **既有 `watch.py` 编码问题**：属于独立既有问题，不作为本次优化的失败证据，但必须留档，且不得用其单独证明成功或失败。

**暂停升级（不立即回滚，但不得进入下一阶段）：**

- 内存或耗时按第 5.2 节统一规则判定为整项任务黄色；
- 外部异常（外部 SMTP/网络/邮箱送达异常，且代码产物与基线完全一致）；
- 基线复算因第 4.4 节资源门禁中止，且生产任务本身未触发红线；
- 任何证据缺失或快照校验失败，导致无法确认通过门槛。

---

## 6. 回滚触发条件与步骤

### 6.1 触发

- 第 5.3 节任一红线；
- 用户在任何时刻明确要求回滚；
- 灰度阶段发现生产状态与基线记录不一致，且无法在下一任务前确认安全。

### 6.2 回滚步骤（获批范围内）

1. 立即停止灰度操作，记录触发时间、任务名、日志尾部和现场哈希；不得继续下一阶段验证。
2. 若相关任务仍在运行，等待其自然结束；若卡死/超时，记录 PID 后仅终止该任务对应的 `python.exe` 子进程，不结束其他进程、不改任务定义。
3. 从 `PHASE2_PROD_DEPLOYMENT\backup\prod_7files\` 按原相对路径恢复 7 个文件，逐文件覆盖并计算 SHA256，确认全部等于第 1.1 节 baseline 值。
4. 复核 1.2 表关联文件和任务 XML 未改变；确认只恢复了 7 个文件，不修改任何配置、数据库、计划任务或业务数据。
5. 保留失败日志、FAILED 状态、marker 和产物，复制到 `PHASE2_PROD_DEPLOYMENT\evidence\incident_<timestamp>\`；**不删除、不改写、不手工补造 marker 或结果文件**。
6. 后续运行处理：
   - 若 16:30 失败且 17:40 前已恢复基线，17:40 兜底可按原逻辑自然补跑；
   - 若 18:10 失败且 20:30 前已恢复基线，且计算 marker 未写入，20:30 鱼头任务按原逻辑自然重试；
   - 若已写入成功 marker 但发现产物不一致，回滚代码后**不删除 marker**，停止并等待用户指示；
   - 不重发、不撤回已发送邮件；如果 19:30 统一日报已发出，记录其发送结果和附件信息并报告。
7. 输出回滚报告：触发原因、恢复前后 7 文件 SHA256、失败产物与日志清单、系统恢复到基线的验证结果、待用户决定事项。

### 6.3 回滚后验证

- 7 个目标文件全部恢复为 baseline SHA256；
- 冻结优化副本 `MEMORY_OPT_PHASE2\runs\optimized` 未被修改，仍保持原哈希；
- 计划任务仍为原配置，无新增/删除/修改；
- 下一次自然触发按基线代码运行（或等待用户另行指示），不得在未获批情况下手工重跑生产任务或发送测试邮件。

---

## 7. 生产任务与通知链路风险

| 链路/任务 | 当前触发与作用 | 本变更相关风险 | 控制措施 |
| --- | --- | --- | --- |
| `4-每日自动.bat` / `A股MA20每日收盘` | 每交易日 16:30:30；依次跑 `main.py update`、`update_today.py`、`main.py daily`（V1）、`main.py daily --variant v2`、`watchpool.py`、`prep_v2_inputs.py`、`ingest_daily.py`、`track_daily.py`；旧 `notify.py` 行已注释，16:30 不发选股邮件 | 依赖 `quant\akshare_data.py`、`indicators.py`、`selector.py`；批处理以 `echo` 结尾会吞退出码；下游 `watchpool` 和次日复盘/盯盘读取 `output\daily_v2` | 日志、产物、基线复算三重验收；16:30 阶段失败在 17:40 前回滚 |
| `11-兜底检查.bat` / `A股MA20收盘兜底` | 17:40:40；发现 V1/V2 产物缺失会补跑，2026-12-31 曾只补跑 `main.py daily --variant v2` | 可能在灰度日再次执行优化后的 `main.py daily --variant v2`；若早盘产物缺失，可能同时补跑 V1/V2 | 把复跑纳入同一日监控；核对其产物、峰值内存和基线一致性 |
| `12-鱼头评分邮件.bat` / `AStock-FishScore-DailyMail` | 18:10:10 与 20:30:30；`run_fish_daily.py` 生成候选/评分/本地预览，不独立发信；20:30 命中 `_calculated_score` 后幂等跳过 | 依赖 `fish_head_research.py`、`fish_head_oos.py`、`fish_pick_today.py`、`fish_score.py` 及 `akshare_data.py`；此前任务因内存峰值失败；批处理吞退出码，必须靠状态 JSON 和日志判断 | 18:10 后立即核对 `鱼头模块状态_<T>.json`、`cron.log` 和产物；失败在 20:30 前回滚；20:30 核对幂等跳过 |
| `AStockMA20_V2_Brief_1930` / `run_scheduled_brief.cmd` | 19:30:30；prep/ingest/track 后调用 `scheduled_send.py --slot 1930`，会发送真实统一日报邮件 | 读取鱼头 JSON/候选与历史 `daily_v2` 等产物；若鱼头失败可能发“降级”邮件而不是阻止发信；正常路径会自动发真实邮件；`LOG_DIR` 观察项仍开放但路径当前存在 | 19:30 前完成鱼头产物校验；发送后检查 `SCHEDULE_RUN` 与 `_unified_send_result` 的 `fish_ok/v2_ok` 和附件；失败记录不重发 |
| `AStockMA20_V2_Brief_2100` | 21:00:00；若行情未更新可能发异常通知，已发送则识别旧 marker | 重复发信风险 | 验收要求日志为 `UNIFIED_ALREADY_SENT`、无第二封邮件 |
| `AStockMA20_SelfCheck_2115` | 21:15:15；只读检查最近 20 个交易日四产物，缺失会发纯文本告警 | 本次部署引发产物缺失时会触发告警邮件；既有自检不改 | 核验 21:15 退出 0，无新增 `_alert_selfcheck_<T>.txt` 或发送失败留底 |
| `A股MA20盘中盯盘` | 工作日 09:30–15:00 每 5 分钟运行；读取 `output\daily_v2` 和持仓 | 不导入本次 7 个文件；已有 `watch.py` UnicodeEncodeError 既有缺陷；若前一日 `daily_v2` 生成错误会影响盯盘名单 | 列入观察项，不作为本次代码验收依据；不修复 |
| `AStock-ForwardSample-FirstCapture-20270104` | 一次性 2027-01-04 18:20:20；读取当日候选/评分/市场档位；其后按约定做 20:35 只读漂移复核 | 在首采或漂移复核完成前部署会污染首采来源边界；与灰度窗口相邻 | 首采失败或证据不完整则当晚自动取消部署，不自动顺延、不补跑、不绕过门槛；首采和 20:35 复核通过后再部署；不修改该任务和 `forward_samples` |
| 手工研究脚本及历史校验器 | 未在计划任务中运行；例如 `tools\plan.py`、`grid.py`、多个 `fish_*` 研究脚本会导入被替换模块；`v3_1_discipline\code\validate_v31.py`、`v3_2_tracking_learning\code\build_v32.py`、`v3_learning_platform\code\validate_v3_phase1.py` 等内嵌旧文件哈希 | 部署后旧哈希校验会按设计报告不一致；手工脚本可能表现不同 | 灰度期间禁止运行这些脚本；不修改旧校验器；如后续需处理，另行立项 |

---

## 8. 尚未解决的证据限制

以下两项为必须保留的原始证据限制，不因本次部署方案而消失：

1. 生产核验清单外 87 个既有文件未逐字节前后比较。
2. 未在原始 Windows 环境重新运行全套测试或重新测量峰值内存。

其他已知边界（沿用第二阶段报告与只读检查）：

- 端到端一致性只对 2026-12-31 数据快照做过完整对比，没有对其他交易日逐一重跑；`build_panel_window` 早于尾部窗口分支仅做过合成测试。
- XLSX 文件 ZIP 容器字节不同，但已验证单元格值与样式一致。
- 隔离测量中鱼头评分首次和 daily V2 耗时略慢（约 +3.4%、+5.1%），不能宣称全面加速。
- 未做长时间同进程内存泄漏曲线；异常输入测试未新增表头-only 拒收逻辑，缺 `stock_basic.csv` 的外部抓取分支未真实联网测试。
- 第二阶段未验证真实邮件/SMTP 链路；本次生产灰度将首次在真实通知链中检验，存在外部 SMTP、邮箱送达和展示格式风险。
- `OBS-20270101-LOGDIR-01` 仍为 `OPEN`；`watch.py` 的既有编码异常仍是独立观察项；本次均不修复。
- 本方案仅为只读核查和方案设计，不能表述为部署完成或生产恢复验证通过。

---

## 9. 需要用户另行批准的具体执行范围

以下 A–D 项是本次申请的完整执行范围，必须明确批准；未获批前，执行方不得写入生产、不得替换文件、不得触发部署验证或生产运行：

- **A. 文件替换范围**：在批准的时间窗口内，按第 3.2 节固定顺序将第 1.1 节列明的 7 个文件（准确路径、生产 baseline SHA256、优化版 SHA256 见第 1.1 节表）从 `MEMORY_OPT_PHASE2\runs\optimized\` 替换到 `C:\Users\西早\AStockMA20` 对应路径；不修改第 1.2 节关联文件及任何计划任务。7 个文件作为一个不可分割的版本单元整体替换；任一文件校验失败、复制不完整或部署后检查失败，按第 6 节恢复全部 7 个基线文件，不允许留下混合版本。
- **B. 备份与验证目录**：允许在 `C:\Users\西早\AStockMA20_DQI_LAB\PHASE2_PROD_DEPLOYMENT\` 下创建 `backup\prod_7files\`、`restore_drill\`、`evidence\`、`canary\`、`reports\`，用于部署前逐字节备份、独立恢复演练、证据留存、隔离基线复算和只读内存采样。除获批替换的 7 个生产目标文件外，不向生产目录写入任何文件；不改变目录权限，不修改任务，不在生产目录内执行编译或产生 `__pycache__` 的验证动作。
- **C. 灰度与正常通知**：允许部署后的交易日按原计划运行生产任务（包括 16:30、17:40、18:10、19:30、20:30、21:00、21:15 任务），接受正常触发的 19:30 统一日报与 21:15 自检/告警邮件；允许在独立目录对同交易日输入快照做基线复算，须受第 4.4 节资源门禁约束（启动前至少 10 GiB 可用物理内存和 12 GiB 提交余量，峰值可能约 8 GiB，串行并避开生产任务执行中）；复算资源中止只暂停灰度验收，不单独触发代码回滚。逐任务验收标准以第 4.2 节为准，内存/耗时绿黄红阈值以第 5.2 节统一规则为准，必须连续观察 `T`、`T+1` 两个交易日（第 4.2 节 G4）。验收必须依据实际产物、运行记录和独立校验，不能只看任务退出码；17:40 等重复运行必须识别并记录。
- **D. 自动回滚**：发生第 5.3 节任一红线或用户要求时，授权执行方按第 6 节从 `backup\prod_7files\` 恢复全部 7 个文件并输出回滚报告；恢复后必须逐文件核验 7 个 SHA256 等于第 1.1 节 baseline 值，并核验第 1.2 节关联文件和任务 XML 未变。任一恢复校验失败则立即停止全部后续操作、标记 `ROLLBACK_FAILED` 并报告用户。不修改任务、不删除日志/产物/marker、不补造数据，不重发或撤回已发送邮件。

**明确不纳入本次授权的事项：**

- 不授权临时阻断或禁用 19:30 统一日报，不授权修改/停用 `AStockMA20_V2_Brief_1930` 或任何其他计划任务。若在 19:30 前确认硬失败，执行方只能立即回滚 7 个文件、保留证据并报告；既有 19:30 任务仍可能按原逻辑继续执行，该残余风险由本方案明确登记。
- 不授权修复 `tools\watch.py` 编码异常、`scheduled_send.py` 的 `LOG_DIR` 问题或 `OBS-20270101-LOGDIR-01`。
- 不授权修改或补跑 2027-01-04 首采、修改 `forward_samples`、自动顺延首采失败后的部署或绕过首采/漂移复核门槛；首采失败后如需重新建立前向样本条件，须另行方案与授权。

**灰度收口规则：** 连续两个交易日全部达标后，执行方只提交灰度结果报告和证据清单，不自行进入部署完成确认、不启动 DQI P1 或第三阶段；是否将本次部署登记为正式生产基线，由用户另行确认。

### 当前状态（审批前）

| 项目 | 状态 |
| --- | --- |
| 生产部署 | 未批准、未执行 |
| 生产文件变更 | 0 |
| 计划任务变更 | 0 |
| 隔离冻结代码 | 保持冻结，未修改 |
| 生产发送邮件/提醒 | 本轮方案编制未触发 |
| 下一道门槛 | 用户审查本方案正文并明确批准第 9 节 A–D 及执行窗口 |

---

## 附录 A：审批后关键操作脚本模板（当前禁止运行）

> 以下模板仅作为获批后执行的完整失败处理流程；**当前不得运行**。脚本实现第 3.2 节逐文件复制后立即校验、任一步失败即恢复全部 7 个文件并逐个校验；恢复失败时置 `ROLLBACK_FAILED` 并停止。执行前仍须完成第 2.2 节动态门禁和人工确认无生产任务运行。

```powershell
$ErrorActionPreference = 'Stop'
$prod = 'C:\Users\西早\AStockMA20'
$opt  = 'C:\Users\西早\AStockMA20_DQI_LAB\MEMORY_OPT_PHASE2\runs\optimized'
$work = 'C:\Users\西早\AStockMA20_DQI_LAB\PHASE2_PROD_DEPLOYMENT'
$backupRoot = Join-Path $work 'backup\prod_7files'
$drillRoot  = Join-Path $work 'restore_drill'
$evidenceDir = Join-Path $work 'evidence'
$statePath = Join-Path $evidenceDir 'deployment_state.json'

$files = @(
  'quant\indicators.py',
  'quant\selector.py',
  'quant\akshare_data.py',
  'tools\fish_head_oos.py',
  'tools\fish_head_research.py',
  'tools\fish_pick_today.py',
  'tools\fish_score.py'
)

$baseline = @{
  'quant\akshare_data.py'      = 'B7A2FDC4172F3C9C91A798B652D71655455766E65FF7FCB58C06DA52D42B70E0'
  'quant\indicators.py'        = 'F2122C9DE2CAD9601D4ABC0207F25835BDF138A9F5BD52EFE4C62CFF1696C5BE'
  'quant\selector.py'          = 'EA70BA09FB92E254CA15E90607E412BE6F207A1458FF39EC1B5734639BEAAB89'
  'tools\fish_head_oos.py'     = 'F52B6010C778EC0A1D086743413757D986EC6BF197B8399B09294BB649CBD2BA'
  'tools\fish_head_research.py'= 'E4A573EA426F5E214D752BA94BAEA542188D75D6FF0ED38C89F434B0EDF53FB4'
  'tools\fish_pick_today.py'   = '01015D49B95F9D3021D3A7421463CB15697855C11B48983C0D68495108E6C17A'
  'tools\fish_score.py'        = 'AE8796DB245DCC9F5058561F17035B16836D750FFB21A70BEAE2390701894B73'
}

$optimized = @{
  'quant\akshare_data.py'      = '583DC59D65C30E47EF9DF9ABDACBD129C8D694FACA52A04BD39C094472DDB055'
  'quant\indicators.py'        = 'EDB2E78467B3A4114598D64873C63990D84A1AADC4435AF7C9B2B35DA435D75A'
  'quant\selector.py'          = '8A86A24C13EB5B13597B012B8063A9A87221193A973207E83D013302EA3F5A17'
  'tools\fish_head_oos.py'     = '6153EEB57E38B0247EAF4B5D5F611EB1DE78B88920B9E6A0D199FBBD15A2A9A4'
  'tools\fish_head_research.py'= '65142ACBFBD99510C244C14F6284A5C755477B307FECF5684B583591A745C4F9'
  'tools\fish_pick_today.py'   = '5A1B5882A95F3B6B334C31AA7BEC5674EBCD6DB70A8301F0E8072786D997416D'
  'tools\fish_score.py'        = '37B3C04DF2CC91B5182D482F71AB613320CFF89A9AC946F21ECEE9F752AF917F'
}

function Get-Sha256Hex([string]$Path) {
  if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { throw "文件不存在：$Path" }
  return (Get-FileHash -Algorithm SHA256 -LiteralPath $Path).Hash.ToUpperInvariant()
}

function Assert-AllHashes([hashtable]$Expected, [string]$Root, [string]$Label) {
  foreach ($rel in $files) {
    $actual = Get-Sha256Hex (Join-Path $Root $rel)
    if ($actual -ne $Expected[$rel]) {
      throw "$Label 哈希不一致：$rel expected=$($Expected[$rel]) actual=$actual"
    }
  }
}

function Set-DeployState([string]$Phase) {
  New-Item -ItemType Directory -Force -Path $evidenceDir | Out-Null
  [pscustomobject]@{
    phase = $Phase
    timestamp = (Get-Date).ToString('o')
  } | ConvertTo-Json | Set-Content -LiteralPath $statePath -Encoding UTF8
}

function Restore-Baseline {
  foreach ($rel in $files) {
    $src = Join-Path $backupRoot $rel
    $dst = Join-Path $prod $rel
    if ((Get-Sha256Hex $src) -ne $baseline[$rel]) { throw "备份哈希异常，拒绝恢复：$rel" }
    Copy-Item -LiteralPath $src -Destination $dst -Force
    $actual = Get-Sha256Hex $dst
    if ($actual -ne $baseline[$rel]) {
      throw "恢复后哈希不一致：$rel expected=$($baseline[$rel]) actual=$actual"
    }
  }
  Assert-AllHashes $baseline $prod 'ROLLBACK'
}

# 0) 动态门禁：锁和正在运行的 AStockMA20 Python 进程检查（仍须人工核对任务状态）
if (Test-Path -LiteralPath (Join-Path $prod 'output\.prep_v2.lock')) { throw '存在 output\.prep_v2.lock，停止部署' }
$busy = Get-CimInstance Win32_Process -Filter "Name = 'python.exe'" |
  Where-Object { $_.CommandLine -and $_.CommandLine -match 'AStockMA20' }
if ($busy) { throw '检测到 AStockMA20 相关 python.exe 正在运行，停止部署' }

Set-DeployState 'PRECHECK'
# 1) 部署前核对源、对照生产、备份、恢复演练
Assert-AllHashes $optimized $opt 'OPTIMIZED_SOURCE'
Assert-AllHashes $baseline $prod 'PRODUCTION_PRE'
foreach ($rel in $files) {
  $src = Join-Path $prod $rel
  $dst = Join-Path $backupRoot $rel
  New-Item -ItemType Directory -Force -Path (Split-Path $dst) | Out-Null
  if (Test-Path -LiteralPath $dst) {
    if ((Get-Sha256Hex $dst) -ne $baseline[$rel]) { throw "已有备份与 baseline 不一致，停止：$rel" }
  } else {
    Copy-Item -LiteralPath $src -Destination $dst -Force
  }
}
Assert-AllHashes $baseline $backupRoot 'BACKUP'
foreach ($rel in $files) {
  $drillDst = Join-Path $drillRoot $rel
  New-Item -ItemType Directory -Force -Path (Split-Path $drillDst) | Out-Null
  Copy-Item -LiteralPath (Join-Path $backupRoot $rel) -Destination $drillDst -Force
}
Assert-AllHashes $baseline $drillRoot 'RESTORE_DRILL'
Set-DeployState 'BACKUP_VERIFIED'

# 2) 按固定顺序整体替换；每个文件复制后立即校验；任一失败全量回滚
try {
  Set-DeployState 'REPLACING'
  foreach ($rel in $files) {
    $src = Join-Path $opt $rel
    $dst = Join-Path $prod $rel
    if ((Get-Sha256Hex $src) -ne $optimized[$rel]) { throw "优化源文件哈希异常：$rel" }
    Copy-Item -LiteralPath $src -Destination $dst -Force
    $actual = Get-Sha256Hex $dst
    if ($actual -ne $optimized[$rel]) {
      throw "替换后哈希不一致：$rel expected=$($optimized[$rel]) actual=$actual"
    }
  }
  Assert-AllHashes $optimized $prod 'POST_DEPLOY'
  Set-DeployState 'REPLACED_PENDING_G0'
} catch {
  $deployError = $_.Exception.Message
  Set-DeployState 'ROLLBACK_TRIGGERED'
  try {
    Restore-Baseline
  } catch {
    Set-DeployState 'ROLLBACK_FAILED'
    throw "ROLLBACK_FAILED：部署失败且恢复校验失败。部署错误=$deployError；恢复错误=$($_.Exception.Message)"
  }
  Set-DeployState 'ROLLED_BACK'
  throw "ROLLED_BACK：部署失败，已恢复全部 7 个 baseline 文件并通过哈希校验。原始错误=$deployError"
}

# 3) 成功到达此处后，再执行 G0 的关联文件/任务 XML/数据快照检查。
#    若 G0 其他项目异常，按第 3.2/第 6 节调用 Restore-Baseline 并记录 ROLLED_BACK。
```

执行时须把最终 JSON 证据写入 `PHASE2_PROD_DEPLOYMENT\evidence\`，不得写入生产目录、不得覆盖原第二阶段交付包。若脚本在复制/恢复过程中意外中断、重启或掉电，按第 3.3 节先核对 7 个文件一致性，不得直接继续灰度。
