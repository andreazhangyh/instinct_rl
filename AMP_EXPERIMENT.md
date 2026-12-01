# amp-sonic 算法分支

与 InstinctLab 的同名分支配套，用于指定 OmniRetarget G1 的全平地 Sonic AMP。

修复 WASABI 的 `logit_weight_decay` 损失项到 `discriminator_logit_weight_decay_coef` 的映射，避免回落到 1.0；实际使用配置值 0.04。保留原始 raw AMP 奖励，由 PPO 的 `discriminator_reward_coef` 应用一次，当前配置为 0.25。存储和更新接口沿用原版。

任务注册、模型/数据路径和训练命令见 InstinctLab 同名分支的 `AMP_EXPERIMENT.md`。
