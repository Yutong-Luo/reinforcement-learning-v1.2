# CS100709 Reinforcement Learning Project · v1.2

This project uses two LSTM policies to control a bipedal robot as it walks and crosses obstacles in Gymnasium's `BipedalWalker-v3` environment with `hardcore=True`. Version 1.2 uses the pretrained weights from v1.0 and tunes the action controller on the five course maps. All five maps share one set of parameters. The controller selects actions from the current observation and recent movement history.

## Controller improvements

- Adjusted the mixing weights and output gains of the short-history and long-history policies. Calibrated the action scale separately for each of the two hips and two knees.
- Enabled the existing tilt feedback mechanism. Between the main decision frames, the controller corrects the previous action if the absolute torso angle reaches approximately 13.7°.
- On each main decision frame, blended approximately 0.83% of the previous action into the new action to smooth transitions.

## Running the course evaluation

Place `train.py`, `a2c.model`, and `evaluation_pdf.ipynb` in the same directory. Open Anaconda Prompt on Windows and navigate to that directory. For a first-time setup, run:

```bat
conda create -n rl_walker python=3.10.22 -y
conda activate rl_walker
python -m pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cpu
python -m pip install "gymnasium[box2d]==1.4.0" Box2D==2.3.10 numpy==2.2.6 pygame-ce==2.5.8 matplotlib==3.10.9 jupyterlab ipykernel
python -m ipykernel install --user --name rl_walker --display-name "Python (RL Walker / PDF)"
```

Once the environment is configured, launch the notebook:

```bat
conda activate rl_walker
python -m jupyter lab evaluation_pdf.ipynb
```

Select the **Python (RL Walker / PDF)** kernel and run all cells. The notebook loads the model once, creates one environment, and resets that environment for each seed in order. It renders every frame and prints the return for each episode and the five-episode mean.

## Local evaluation results

| Seed | 1 | 3 | 5 | 7 | 9 | Mean |
|---|---:|---:|---:|---:|---:|---:|
| v1.2 return | 317.14 | 316.56 | 319.99 | 320.80 | 319.81 | **318.86** |

Under the same evaluation procedure, v1.0 achieved a mean return of 310.00. Version 1.2 improved the mean by 8.86 points and completed all five courses. These figures describe performance on the five seeds used for parameter selection.

## Pretrained weights

The two LSTM checkpoints, `ep7000_lstm_actor.pth` and `ep7200_lstm_actor.pth`, come from the MIT-licensed BipedalWalker-V3 project. The copyright and license notice is included in `train.py`. [Upstream source at the revision used](https://github.com/LinHao-city/BipedalWalker-V3/tree/91b8c9ddeb929f71bec057c696106d6c5ddd6843)
