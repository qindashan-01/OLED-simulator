# OLED电学拟合建模 — 四任务版 / Four-task edition

对应程序 / Program: `OLED电学拟合建模_四任务含README离线版.html`

> 本说明对应四任务模型，不是手动Fi滑条版或20条JV参数范围扫描版。
> This guide covers the four-task model, not the manual-Fi slider or 20-JV parameter-profile edition.

## 中文使用说明

本说明对应含四种任务选择的模型，与仅逐点Fi手动滑条联动版分开保存。四任务版保留原任务入口及计算行为；本次加入中英文界面与说明，不增加手动滑条或自动重拟合功能。页面顶部“语言 / Language”可选择中文或English，说明、表格、图和提示随之切换；不重算或重置任务、输入和结果，导出字段及数值保持原格式。

### 模型说明：从实际多层器件到等效三层结构

- 本程序的四个任务均采用等效空穴传输层（HTL）／发光层（EML）／等效电子传输层（ETL）的三层结构描述，不要求实际器件只有三个物理层。
- 对于含多个空穴传输层或电子传输层的实际器件，将空穴侧的多个输运层归并为一个等效空穴传输层，将电子侧的多个输运层归并为一个等效电子传输层。模型中的参数描述相应多层堆叠的整体有效行为，不必等同于某一单独材料层的参数。
- 参数设置与优化：各等效输运层的材料参数先取所包含各层相应参数的平均值，作为计算初值，再结合实测J–V数据，在设定范围和模型约束下优化。平均值仅用于初始化，不要求优化后的等效参数仍等于该平均值。
- 厚度设置：等效空穴传输层和等效电子传输层的厚度，分别取其所包含各物理层厚度之和，而不是厚度平均值。
- 操作提示：请先自行估算并输入上述平均初值及总厚度；本次说明不增加自动多层平均功能。任务1仍保持输入不变；任务2/3/4仍遵循先拟合F、仅失败后按已启用开关优化允许参数的规则，不自动开放全部参数。

### 1. 参数与输入

- 先选择非染料掺杂或染料掺杂（一个主体及1–3种客体），填写实际材料参数，或导入已有参数、完整会话、汇总及单编号结果JSON。演示参数和合成JV不是实测数据。
- 电流密度单位mA/cm²，电压V，厚度nm，分子/陷阱密度cm⁻³，迁移率cm²/(V·s)。计算电流要求0<J≤500。JV支持.xlsx、.csv、.tsv，读取Excel第一工作表，推荐表头V、current，兼容J_mA_cm-2等旧表头；无表头时第1列V、第2列J。不自动取绝对值，异常与无解行保留。
- EML渡越及输运使用整体N_EML；组分复合使用Ni=Ci·N_EML，摩尔分数只计一次。各编号厚度可不同，材料参数全体共同。旧独立DOS字段不作为当前输运密度输入。

### 2. 四种任务如何选择

- 任务1：给定复合电流，输入参数完全不变。可用逗号输入1–100个电流，按固定输入求解。染料掺杂可选共同F或四项独立手动H；独立H仅是输入方式，不是自动拟合。切换方式不自动改写H。
- 任务2：最多10对V–J。每对输入一个外部电压与电流及该编号厚度；全部编号共同factor，每对独立一个F。
- 任务3：最多10条JV。每条输入文件或明确选择合成演示；全部曲线共同factor，每条曲线内全部计算点保持一个固定F，不同曲线F可不同。
- 任务4：最多10条JV。每条曲线的每个原始点可有独立Fi，不限制单调性；材料factor、各组分σg及每项迁移率仍全体共同。任务4并非每条曲线一个F，也不自动增加2/3/5/8/10 V检查点。
- 任务2/3/4均由同一点F按各层H=N层/F统一更新四项H；各层N可不同，因此共F不表示H相等。禁止自动独立拟合各层H。选择参与编号（逗号分隔；留空表示全部）后点击“开始”，可中断计算；未完成结果不作为新成功结果。

### 3. F优先与共同参数补救

- 先固定共同材料参数，只拟合F。仅整组F阶段未通过后，才按开关允许共同u/l/m/v的有界补救；factor始终>1，不强制l=m。默认±20%和128次预算可修改，不是材料定律。
- 带隙无序默认固定。须启用factor补救和带隙无序调整，并在F阶段失败后，才可按输入区间调整；0≤σg≤0.15 eV，区间含端点、允许相等。每个组分的σg在全部参与编号、曲线及电流点共用一个值。σg不是轨道无序，不自动重算factor。
- 迁移率默认固定。须显式启用载流子调整，factor补救激活且F阶段失败后才按相对原输入倍数作全局补救；默认0.1–10倍可改，要求0<起始≤终止。四项迁移率各有共同值，不要求彼此相等；不逐点或逐编号调整。密度、厚度及固定界面项不参与补救。

### 4. 范围与验收

- 任务3/4可按原始外部电压或原始电流范围二选一筛选；包含端点、上下限可相等、空白不限。只计算原始点，不插值；范围外行保留状态，不参与拟合和绘图。
- 外部电压=模型内部电压+预设固定界面电压降。最终使用801点求解器核验；全部参与点须同时满足严格时间判据(32)/(33)、正W、电流相对残差≤10⁻⁷，以及任务2/3/4逐点外部电压误差≤0.01 V，才判整组成功。
- W是软优选，留空默认0.1 nm，低于仍正常输出、不作为硬失败条件。失败候选仍输出可计算值，不能把“有电流自洽结果”当作“全部联合拟合通过”。有限搜索不保证唯一或全局最优。

### 5. 结果、无解诊断与灵敏度

- 查看“全部编号·共享参数联合验收”中的整组结论、共同factor、σg及迁移率；再按编号查看状态、实际F/H、时间、电流、W及组分结果。原始输入不被拟合值覆盖。
- 无解诊断分三类：时间条件未通过；时间通过但未检出正W且电流闭合解；已有电流闭合解但目标外部电压未匹配。电流闭合不足时可尝试下调共同F，但须重算全部判据，不保证必然有解。失败点不补造寿命，有限扫描未检出解不等于全域无解。
- 局部灵敏度以当前表单输入为基点，不自动采用反演F。该分析独立于任务2/3/4的共F约束；局部耦合、方向余弦及SVD不等于全局可辨识性证明或拟合后验相关系数。模型输出不是器件老化寿命LT50。

### 6. 保存、恢复与离线使用

- 下载参数JSON保存原始输入；下载完整会话JSON保存输入、编号数据与历史结果，适合继续计算。可下载当前汇总Excel/JSON及各编号独立文件；任务4的point_F表记录逐点Fi。请检查整体和逐行状态，失败输出不是成功拟合。
- 导入历史结果只恢复记录，不代表已用当前约束重新验收；旧密度规则或旧策略结果须重算。输入改变后页面保留旧结果并提示过期，请重新计算。
- 本HTML内嵌计算程序、Excel读写库及本说明，可单文件断网打开，无需Python、服务器或登录。浏览器关闭前请下载完整会话，避免丢失未保存操作。

## English user guide

This guide applies to the model with four task choices, saved separately from the pointwise-Fi manual-slider edition. This edition retains its original tasks and computation. The bilingual interface and guide do not introduce manual sliders or automatic refitting. Use ‘Language’ at the top to select Chinese or English for instructions, tables, plots and messages. Switching does not recalculate or reset tasks, inputs or results; export fields and numerical values retain their original format.

### Model description: reducing a multilayer device to three effective layers

- All four tasks use an effective hole-transport layer (HTL) / emissive layer (EML) / effective electron-transport layer (ETL). The physical device need not contain only three layers.
- For a device with multiple hole- or electron-transport layers, combine the hole-side transport layers into one effective HTL and the electron-side transport layers into one effective ETL. Model parameters describe the overall effective behavior of each stack, rather than necessarily representing any single material layer.
- Parameter initialization and optimization: start each effective transport-layer material parameter from the average of the corresponding constituent-layer values, then optimize against measured J–V data within the specified bounds and model constraints. These averages are initial estimates; optimized effective values need not remain equal to them.
- Thickness: set each effective HTL or ETL thickness to the sum of its constituent physical-layer thicknesses, not their average.
- Operation: estimate and enter the initial averages and total thicknesses yourself; this documentation update does not add automatic multilayer averaging. Task 1 still holds all inputs fixed. Tasks 2/3/4 still fit F first and optimize only permitted parameters after failure and with the relevant options enabled; not all parameters are automatically made adjustable.

### 1. Parameters and input

- Select a neat or host–guest EML (one host and 1–3 guests). Enter actual material parameters or import existing parameter, full-session, combined-result or per-device result JSON. Demo parameters and synthetic JV curves are not measurements.
- Units: current density in mA/cm², voltage in V, thickness in nm, molecular/trap density in cm⁻³, and mobility in cm²/(V·s). Calculations require 0<J≤500. JV files may be .xlsx, .csv or .tsv; the first Excel worksheet is read. Recommended headers are V and current; older headers such as J_mA_cm-2 are accepted. Without headers, columns 1 and 2 are V and J. Absolute values are not taken automatically; invalid and unsolved rows are retained.
- EML transit and transport use total N_EML; component recombination uses Ni=Ci·N_EML, counting mole fraction once. Thicknesses may differ by device; materials are shared. Legacy independent DOS fields are not current transport-density inputs.

### 2. Choosing among the four tasks

- Task 1: specify recombination current with all input parameters unchanged. Enter 1–100 comma-separated currents and solve at fixed inputs. Host–guest devices allow either common F or four independently entered H values. Independent H is an input option, not automatic fitting; switching modes does not rewrite H.
- Task 2: up to 10 V–J pairs. Enter one external voltage, current and layer geometry per device. All devices share the factors; each pair has an independent F.
- Task 3: up to 10 JV curves. Upload each curve or explicitly use synthetic demo data. Factors are shared across curves. Every calculated point within one curve uses a single fixed F; different curves may have different F.
- Task 4: up to 10 JV curves. Each original point may have its own Fi, without a monotonicity constraint. Material factors, each component’s σg and each mobility remain shared globally. Task 4 does not use one F per curve and does not automatically add 2/3/5/8/10 V checkpoints.
- Tasks 2/3/4 derive all four H values from H=N_layer/F at each point. Layer densities may differ, so a common F does not imply equal H. Independent layer-H fitting is prohibited. Choose participating device IDs, comma-separated or blank for all, then click Start. Runs can be interrupted; incomplete candidates are not committed as successful new results.

### 3. F-first fitting and shared-parameter rescue

- Fit F first while shared material parameters are fixed. Bounded shared u/l/m/v rescue is allowed only after the whole F-only stage fails and the relevant option is enabled. Factors always exceed 1; l=m is not enforced. Default ±20% and 128 iterations are editable numerical settings, not material laws.
- Gap disorder is fixed by default. Both factor rescue and disorder adjustment must be enabled, and the F stage must fail, before bounded σg changes are allowed. The inclusive range must satisfy 0≤σg≤0.15 eV; equal limits are allowed. Each component has one σg shared across every participating device, curve and point. Gap disorder is not orbital disorder and does not recalculate factors.
- Mobilities are fixed by default. Global mobility rescue requires explicit carrier adjustment, enabled factor rescue and failure of the F stage. Bounds are multipliers of original values, default 0.1–10 and editable, with 0<lower≤upper. Each of the four mobilities has its own global value; the four need not be equal. They are not adjusted pointwise or per-device. Densities, thicknesses and the fixed interface drop are not rescued.

### 4. Calculation ranges and acceptance

- Tasks 3/4 may filter by original external voltage or original current, exclusively. Limits are inclusive, may be equal, and may be left blank. Only original points are calculated; no interpolation is used. Out-of-range rows retain status but are excluded from fitting and plotting.
- External voltage equals internal model voltage plus the preset fixed interface drop. Final verification uses the 801-point solver. Global success requires all participating points to satisfy strict timing criteria (32)/(33), positive W, relative current residual ≤10⁻⁷ and, for tasks 2/3/4, pointwise external-voltage error ≤0.01 V.
- W is a soft preference, defaulting to 0.1 nm when blank. Smaller W is still output and is not a hard failure. Computable values from failed candidates are retained. A current-consistent solution does not mean all joint-fit constraints passed. Finite searches do not guarantee uniqueness or a global optimum.

### 5. Results, failure diagnostics and sensitivity

- Inspect global acceptance, shared factors, σg and mobilities under ‘All devices · joint acceptance of shared parameters’. Then inspect per-device status, actual F/H, timing, current, W and component results. Fitted values do not overwrite original inputs.
- Three failure classes are distinguished: timing criteria fail; timing passes but no positive-W current-closed solution is found; or a current-closed solution exists but external voltage is not matched. Decreasing F may help insufficient current closure, but all criteria must be rechecked and success is not guaranteed. Failed lifetimes are not fabricated. Finite-search failure is not proof of global nonexistence.
- Local sensitivity is evaluated around current form inputs, not automatically around inferred F. This independent diagnostic does not change the common-F constraint in tasks 2/3/4. Local coupling, direction cosines and SVD are not proofs of global identifiability or posterior parameter correlations. Outputs are not device aging lifetime LT50.

### 6. Saving, restoring and offline use

- Parameter JSON saves original inputs. Full-session JSON also stores numbered-device data and historical results for continuation. Download combined Excel/JSON or individual device files. Task 4 stores pointwise Fi in the point_F sheet. Check global and row-level status: failed output is not a successful fit.
- Importing historical results restores records; it does not certify them under current constraints. Results using old density rules or policies must be recalculated. Changed inputs leave previous results marked stale until rerun.
- This HTML embeds the computation, spreadsheet library and guide, and runs offline as one file without Python, a server or login. Download a complete session before closing the browser to avoid losing unsaved work.

