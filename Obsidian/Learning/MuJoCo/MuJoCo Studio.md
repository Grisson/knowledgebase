## State and Control
MuJoCo has a well-defined #state which is closely related to the notion of a <u>dynamic system</u>. The <u>Dynamic Systems</u> are usually described in the general form
$$ 
\frac{dx}{dt} = f(t, x, u) \text{ where } \begin{cases} \text{t is the time}  \\
x\text{ is state vector}  \\
u\text{ is control vector}  \\
f\text{ is the fucntion that computes the time-derivative of the state}
\end{cases} 
$$

The #state is composed of both individual components and combination components. 
### Physics state
It contains the main quantities which are ==🔴time-integrated during stepping==. 
- Position: ``mjData.qpo``
- Velocity:  ``mjData.qvel``
- Actuator Activation: ``mjData.act``
- History Buffer: ``mjData.history``
- Plastic State: ``mjData.plastic``
- Time: ``mjData.time``
- Plugin state:

### User Inputs
* Control: ``mjData.ctrl``
* User Data: ``mjData.userdata``

## Simulation Loop
![[mj_step]]


[[body]] is a moving reference frame with mass. It has no shape, is invisible and cannot collide.
A [[joint]] says how a [[body]] can move relative to its parent.

[[geom]] is a geometric shape rigidly fixed to one body and used for collision detection and for rendering.

---

[[state]] is the minimal set of numbers that fully defines the simulation at one instant. It is basically the input.
e.g. 
* [[data.qpos]] stores joint positions
* [[data.qevl]] stores joint velocities
* [[data.ctrl]] stores actuator commands
* [[data.time]] stores simulation time

[[derived values]] are the output which MuJoCo can always recalculates from the [[state]]. The are computed from the state by [[mj_forward]] method.
e.g. 
* [[data.xpos]], [[data.xmat]] stores where each body is in the world
* [[data.geom_xpos]] stores where each geom is that is what the render draws
* [[data.contact]] stores which geoms are touching
* [[data.qacc]] stores resulting acclerations.
* [[data.sensordata]] store sensor readings

[[state(qpos)]] --([[mj_forward]])--> [[derived values(xpos)]]

[[qacc]] = [[mj_forward]]([[qpos]], [[qvel]], [[ctrl]])
[[qvel_next]] = [[qvel]] + [[qacc]] * dt
[[qpos_next]] = [[qpos]] + [[qvel_next]] * dt

---

[[mj_forward]] only read  the state([[qpos]], [[qevl]], [[ctrl]], [[time]]), run the entire pipeline([[kinematics]], [[collision detection]], [[constraint solve]]) and overwrites [[data.xpos]], [[data.qacc]]
[[mj_kinematics]] is cheapest option if only pose are needed
[[mj_camlight]] is included in [[mj_forward]]
[[mj_step]] is [[mj_forward]] + numerical integration over one timestep

---

model.joint
model.body
model.jnt_type
mujoco.mjtJoint

---

__Q__: I got "Target not found: {view.target}" error when I run mujoco studio on windows  
__A__: That error is a bug in MuJoCo 4.0.1's Python viewer. In the default graphics mode the viewer tries to draw straight to the window, and the 4.0.1 code then looks up a drawing target with an empty name that was never created. That raises `ValueError: Target not found:`. The `{view.target}` you saw is the source line Python prints in the traceback.

`python -m mujoco.studio.viewer --model=ball.xml --gfx=web`
`python -m mujoco.studio.viewer --model=ball.xml --gfx=opengl_software`

