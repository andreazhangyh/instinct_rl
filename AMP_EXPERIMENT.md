# amp-omniretarget 算法分支

与 InstinctLab 同名分支配套，用于采集 G1、固定箱体、运动及接触 wrench AMP，对照任务使用 motion-only。

保留 logit 正则系数修复和单次 AMP 奖励系数；新增有效历史掩码，仅有效样本进入判别器更新和 AMP 奖励。实现实际更新计数、加权总损失和运动/力/力矩输入梯度诊断。有效标记不作为 D 输入；当前掩码路径仅支持单 GPU 前馈 AMP。

模型、完整专家数据、同步特征构造、终止封存、恢复和评估工具位于 InstinctLab 同名分支。外部数据与训练产物继续独立保存。详见该仓库的 `AMP_EXPERIMENT.md`。
