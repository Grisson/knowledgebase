## venv
create a new folder -> create venv to host all related library

## playground
#playground a.k.a. mujoco_playground. It is not the simulator.  It is the layer that ==🟡turns the simulator into ready-made learning tasks==.

it contains *task*, *robot model files*, *training command*, *viewing command*
and *Real Hardware*(deploy, teleop, sysid).

> [!note] Without playground, you would write all of step 4 yourself: the scene, observations, rewards, resets and randomisation.

> [!note] A different stack: MJX + BRAX

## launch command
```bash
.venv/bin/playground train rsl_rl --env SO101PickCube --logdir "$PWD/logs/pickcube"
```
- *train* is the command which is used to lookup in a table
- *rsl_rl* which RL library to train with
- *--env SO101PickCube* is registered task

The previous command is equivalent to 
```bash
.venv/bin/python -m mujoco_playground.rl.rsl_rl.train --env SO101PickCube --logdir "$PWD/logs/pickcube"
```



## verification
### Resource Monitoring
1. watch -n 1 nvidia-smi
   refresh build-in dashboard very 1 second
2. nvtop
   new to install
### Watch Robot
```bash
.venv/bin/python play_compat.py --env SO101PickCube --resume_path "$PWD/logs/pickcube/model_99.pt"
```
```bash
.venv/bin/playground play rsl_rl --env SO101PickCube --resume_path "$PWD/logs/pickcube/model_99.pt" --gfx ""# this may fail
```


