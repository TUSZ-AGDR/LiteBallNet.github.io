# LiteBallNet 项目网页内容清单

网页内容以 `liteballnet_icassp2027.tex` 为主依据。`LiteBallNet_appendix.tex` 中的分析素材仍保留在工程内，但 ICASSP 公开版已注释隐藏。

## 一、来自四页 ICASSP 论文，已经加入

| 内容 | 网页位置 | 状态 |
|---|---|---|
| 标题、作者、School of Artificial Intelligence、通讯作者 | 首屏 | 已核对 |
| SZTU 资助信息 GDRC202411 | 首屏 | 已加入 |
| 完整摘要 | Abstract | 已按源码更新 |
| 三项贡献 | Abstract | 已转为三张简洁卡片 |
| Figure 1 网络结构 | Method | 已加入 PNG 与矢量 PDF |
| 三帧输入、DS U-Net、CA、HN | Method | 已按正文归纳 |
| 4-pixel evaluation protocol | Method | 已明确 |
| Figure 2 精度–延迟图 | Results | 已加入 PNG 与矢量 PDF |
| 完整跨运动对比表 | Results | 已加入全部方法和指标 |
| 完整 CA/HN 消融表 | Results | 已加入 |
| Badminton / Table Tennis / Tennis F1 | Demos、Results | 0.9361 / 0.9859 / 0.9517 |
| 45,644 parameters、1.876 GMAC | 首屏、Deployment | 已加入 |
| RTX 3060 Laptop 86.30 FPS、RK3588 NPU 37.0 ms / 约 30 FPS | 首屏、Results、Deployment | 已按重新测试结果更新 |

## 二、演示视频与已隐藏的附录分析

| 内容 | 网页位置 | 公开作用 |
|---|---|---|
| Tennis / Badminton / Table Tennis 视频 | Demos | 展示真实连续跟踪输出 |
| 三个视频封面 | Demos | 视频加载前显示代表帧 |
| Badminton / Table Tennis / Tennis RK3588 端侧视频 | Deployment | 展示 RKNN/NPU 模型推理及画面内吞吐率 |
| 跨运动实拍端侧原型视频 | Deployment | 展示 RK3588 NPU 原型系统在三类运动上的实际运行画面与轨迹输出 |
| 四个 RK3588 视频封面 | Deployment | 端侧视频加载前显示代表帧 |
| Coordinate Attention internals | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |
| Hard-negative construction | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |
| Frame-matched component ablation | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |
| Confidence-conditioned cases | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |
| Local HN comparison | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |
| Temporal response evolution | Supplementary analysis | ICASSP 公开版已注释隐藏；journal 扩展版可恢复 |

## 三、现阶段仍不公开或仍需补充

| 优先级 | 内容 | 处理建议 |
|---:|---|---|
| 1 | 正式论文 PDF / arXiv / IEEE Xplore | 确认公开时间后启用 Paper 按钮 |
| 1 | 完整代码、权重和 RKNN 模型 | 录用后发布；当前仅显示不可点击的发布提示，不提供 private 链接 |
| 2 | 可复现环境与推理命令 | 加入 GitHub README |
| 2 | 数据集与视频许可说明 | 在仓库和项目页明确来源与许可 |
| 2 | RK3588 端侧测试说明 | 已加入演示；后续公开代码时补充设备、线程和计时配置 |
| 3 | BibTeX | 论文公开后增加复制按钮或文本块 |

## 四、困难场景分析（2026-12-07 新增，`#hard-scenes`）

| 内容 | 网页位置 | 说明 |
|---|---|---|
| 红圈/绿圈标注约定图例 | Hard-scene robustness 顶部 | 同心＝正确、仅绿圈＝漏检、分离并连灰线＝定位错误 |
| 表 5 各场景 F1 矩阵 | 同上 | 7 个困难场景 × 3 运动；F1 < 0.85 的格子标红底 |
| 图 3 F1–球速曲线、图 4 F1–纵向位置曲线 | 同上 | 素材 `assets/figures/fig_s11_*`、`fig_s12_*` |
| 表 6 各运动逐场景明细（可见帧/占比/P/R/F1/误差 px） | 三运动标签页内 | F1 标签页切换表格与图集 |
| 21 组定性图集（7 场景 × 3 运动，每组 8–9 张裁剪图） | 图集折叠区 | 素材 `assets/hardscenes/image*.jpg`，默认折叠 |

## 五、HN 消融与轨迹层实验（2026-12-07 新增）

| 内容 | 网页位置 | 数据出处 |
|---|---|---|
| 表 3 HN 权重扫描 λ=0.02/0.05/0.08/0.16 | `#results` 内、表 2 之后 | `exps/lambda_sweep/*` 与 `exps/v38_essay_ablation/full_seed37` 的 metrics.csv |
| 掩码位置置换对照 0.9256 vs 0.9063、掩码推理期禁用 0.9859 | **未上网页**（2026-12-07 按要求删除 Control 段） | `exps/b1/perm_seed37`、`exps/v38_essay_ablation/hardneg_seed37`（同为 epoch 35）、`exps/openttgames_v38/tt_mask_disabled`；仅保留在 rebuttal 答复信中 |
| 表 4 轨迹层四配置消融 | 新章节 `#trajectory` | `exps/ablation_trajectory/trajectory_comparison.csv` |
| 阈值扫描 | **未上网页**（2026-12-07 按要求删除表格与结论句） | `exps/threshold_trajectory/full.csv`；仅留在 rebuttal |
| 五个自定指标的定义与公式（命中/中断/稳定覆盖率/抖动 p95/命中率） | `#trajectory` 的 How each metric is computed | `versions/v3_lightweight/liteballnet/trajectory.py` |

> 表 3 的数字取自各 run 自己的 best_validation.json（阈值 0.90–0.95）；表 2 的网球 0.9517 是同一 checkpoint 在发布阈值 0.82 下的值，两处差异已在表 3 图注中说明。

> 数据来源 `deliverables/困难场景定性.docx`。场景定义依赖球场线、球员框等几何线索，
> 公开前需确认这些条件描述是否可以对外发布。

## 六、发布前核对

- [ ] 论文公开时间已经确认，Paper 链接不会提前泄露投稿材料。
- [ ] 录用后再将代码仓库转为 public，并解除网页中 Code 入口的禁用状态。
- [ ] 所有视频来源允许网页展示与再分发。
- [ ] 表格数字与最终 `liteballnet_icassp2027.tex` 保持一致。
- [ ] 明确同一网络架构分别训练三个 checkpoint，而不是同一 checkpoint 同时处理三种运动。
- [ ] HN 始终标为 training-only。
- [ ] RK3588 数值只描述模型推理，不冒充完整端到端延迟。
- [ ] 桌面端和手机端均检查图片、视频、表格与折叠内容。
