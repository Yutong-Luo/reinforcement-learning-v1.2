# CS100709 强化学习项目 · v1.2

本项目使用双 LSTM 策略控制双足机器人在 Gymnasium 的 `BipedalWalker-v3` 困难模式（`hardcore=True`）中行走和跨越障碍。v1.2 沿用 v1.0 的预训练权重，针对课程指定的五张地图优化动作控制。所有地图共用一套参数，机器人根据当前观测和近期运动历史选择动作。

## 算法改进

- 调整长、短历史策略的融合比例及输出增益，并分别校准两个髋关节和两个膝关节的动作幅度。
- 启用原有的倾斜反馈机制。两次主决策之间，若机身倾角达到约 13.7°，控制器会提前修正动作。
- 在主决策帧混入约 0.83% 的上一次动作，使相邻动作过渡更平滑。

## 运行课程评测

将 `train.py`、`a2c.model` 和 `evaluation_pdf.ipynb` 放在同一目录。在 Windows 的 Anaconda Prompt 中进入该目录。首次配置可执行以下命令：

```bat
conda create -n rl_walker python=3.10.22 -y
conda activate rl_walker
python -m pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cpu
python -m pip install "gymnasium[box2d]==1.4.0" Box2D==2.3.10 numpy==2.2.6 pygame-ce==2.5.8 matplotlib==3.10.9 jupyterlab ipykernel
python -m ipykernel install --user --name rl_walker --display-name "Python (RL Walker / PDF)"
```

已配置好环境时，只需运行：

```bat
conda activate rl_walker
python -m jupyter lab evaluation_pdf.ipynb
```

在 Notebook 中选择 **Python (RL Walker / PDF)** 内核并运行全部单元格。程序加载一次模型、创建一个环境，依次用五个种子重置环境并逐帧显示。五局结束后输出各局累计回报和平均值。

## 本地评测结果

| 种子 | 1 | 3 | 5 | 7 | 9 | 五局平均 |
|---|---:|---:|---:|---:|---:|---:|
| v1.2 回报 | 317.14 | 316.56 | 319.99 | 320.80 | 319.81 | **318.86** |

相同评测流程下，原版 v1.0 平均回报为 310.00。v1.2 平均提高 8.86 分，五局全部通关。这五个种子也用于参数选择，因此结果反映的是指定地图上的表现。

## 权重来源

两组预训练 LSTM 权重取自 MIT 许可的开源项目，使用的检查点为 `ep7000_lstm_actor.pth` 和 `ep7200_lstm_actor.pth`。版权和许可声明见 `train.py`。[上游项目及对应版本](https://github.com/LinHao-city/BipedalWalker-V3/tree/91b8c9ddeb929f71bec057c696106d6c5ddd6843)
