The top-level simulation function `mj_step` does two things:
1. compute [[forward dynamics]] in continuous time
2. integrate over a time period specified by `mjModel.opt.timestep`

[[forward dynamics]]computes the acceleration `mjData.qacc` at time `mjData.time`, given the #state  (`qpos`/`qvel`) and #control at time `mjData.time`

The numerical integrator advances the #state (`qpos`/`qvel`) and time to `mjData.time`+`mjMdoel.opt.timestep`.

`mj_step` can be spited into `mj_step1` and `mj_step2`

## Nuances

`mj_step` computes the derived values first and integrates last, so when it returns, `qpos`/`qvel` have moved one step ahead of everything derived from them.

| Loop                                   | Fresh data when control is computed? |
| -------------------------------------- | ------------------------------------ |
| `mjcb_control` callback + `mj_step`    | yes                                  |
| `mj_step1`, set `d->ctrl`, `mj_step2`  | yes                                  |
| `mj_forward`, set `d->ctrl`, `mj_step` | yes, at about 2x cost                |
| set `d->ctrl`, `mj_step`               | Only `qpos`, `qvel`, `time`          |

```python
import mujoco

m = mujoco.MjModel.from_xml_string("""
<mujoco><worldbody><body><joint name="j" type="slide" axis="0 0 1"/><geom size=".1"/></body></worldbody>
<sensor><jointpos joint="j"/></sensor></mujoco>""")

d = mujoco.MjData(m)

for _ in range(3):
	mujoco.mj_step(m, d)
	print(f"qpos={d.qpos[0]:.6f}  sensordata={d.sensordata[0]:.6f}")

mujoco.mj_forward(m, d)
print(f"after mj_forward: qpos={d.qpos[0]:.6f}  sensordata={d.sensordata[0]:.6f}")

print("+++")

for _ in range(3):
	mujoco.mj_forward(m, d)
	print(f"after mj_forward: qpos={d.qpos[0]:.6f}  sensordata={d.sensordata[0]:.6f}")
	mujoco.mj_step(m, d)
	print(f"after mj_step: qpos={d.qpos[0]:.6f}  sensordata={d.sensordata[0]:.6f}")



```

## References

Option 1:
```python
while (d->time < 10) {
  mj_forward(m, d);     // refresh derived quantities for the current state
  mycontroller(m, d);   // sets d->ctrl from fresh data
  mj_step(m, d);        // repeats the forward pass, then integrates
}
```

Option 2:
```python
while (d->time < 10) {
  mj_step1(m, d);
  mycontroller(m, d);
  mj_step2(m, d);
}
```

Option 3:
```python
mjcb_control = mycontroller; // install

while (d->time < 10) {
  mj_step(m, d); // calls mycontroller internally
}
```

Both Option 1 and Option 2 give controller __current__ derived data 