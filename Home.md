# 三人跑得快强化学习项目

本 Wiki 是项目的入门导航：先体验规则策略单局，再了解示例模型、训练与评估，以及规则和代码结构。完整参数与最新说明以 [README](https://github.com/LWJII/paodekuai_Douzero/blob/main/README.md) 为准。

## 项目概览

项目训练一个玩家与两个固定规则玩家对局。虽然保留了 DouZero 的脚本命名，实际算法是对合法候选动作打分的 Dueling Double DQN，使用经验回放和目标网络；它并未实现 DouZero 的完整蒙特卡洛回报、自对弈和分布式采样。

## 快速开始

获取仓库并在项目根目录运行下列命令。建议 Python 3.11，代码使用 Python 3.10 及以上的特性。

```bash
git clone https://github.com/LWJII/paodekuai_Douzero.git
cd paodekuai_Douzero
python single_game.py --seed 42
```

单局只需 Python 标准库，三名玩家均使用规则策略，不加载训练模型。`--quiet` 只显示结果；`--animate` 播放回放，需要 Matplotlib 和桌面图形后端。演示展示三家手牌，训练时智能体只能看到自己的手牌和公开信息。

训练、模型评估和测试需要依赖：先激活自己的 Python 环境，运行 `python -m pip install -r requirements.txt`；完整测试运行 `python -m unittest discover -s tests -v`。

## 示例模型与评估

仓库提供一份[示例权重](https://github.com/LWJII/paodekuai_Douzero/blob/main/examples/policy_seed20042_2000.pt)：训练种子 20042，座位 0 与两名规则玩家对局 2,000 局后的策略参数及加载规格，不含续训状态。下面在座位 0 加载权重并贪心选牌，其他两家使用规则策略：

```bash
python test_douzero.py --model examples/policy_seed20042_2000.pt --games 1 --seed 100000 --player-id 0 --device cpu --render
```

单局只展示加载和出牌流程，不代表模型整体表现。固定发牌的结果及限制见 [REVIEW.md](https://github.com/LWJII/paodekuai_Douzero/blob/main/REVIEW.md)；报告提供汇总表，未附原始对比图或 CSV。

## 训练与续训

入门训练可运行 `python train_douzero.py --episodes 20 --batch-size 16 --warmup 32 --save-every 10 --seed 7 --device cpu --output-dir runs/demo`。`policy_N.pt` 是推理模型；`training_state.pt` 是完整续训断点。续训从存档读取参数，`--episodes` 表示累计局数；为新实验指定新目录。

## 规则与代码

本项目约定三人各 16 张，黑桃 3 持有者先出；领出不能过牌，跟牌可主动过牌，先出完者获胜。具体牌型、比较和未实现的玩法见 README 的“采用的规则”，不要将其默认为所有地方规则。

代码入口：`card_utils.py` / `action_utils.py` 处理牌型与动作；`game_core.py` / `agent_rule.py` 负责对局和规则对手；`env.py` 提供学习环境；`model.py` / `dqn.py` 实现模型与算法；`replay_buffer.py` / `train_douzero.py` 负责回放和训练；`single_game.py`、`test_douzero.py`、`compare.py` 用于演示和评估，`tests/` 用于回归测试。