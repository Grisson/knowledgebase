# 1. Assemble
Guide: [SO-ARM101 assembly and calibration - Robo9](https://robonine.com/docs/so-arm101/)
## Board and Motor setup
> [!note] The path I use leverage LeRobot script on Windows. It requires python 3.12.

### Set Up Environment
```bash
> git clone https://github.com/Seeed-Projects/lerobot.git
> cd .\lerobot\
> & "C:\Program Files\Python312\python.exe" -m venv .venv
> .venv\Scripts\Activate.ps1
> pip install -e ".[feetech]"
```

### Set Motor ID
Only the leader arm mixes servo types.

| ID  | Joint               | Label on servo | Gear ratio |
| --- | ------------------- | -------------- | ---------- |
| 1   | Shoulder pan (base) | ST-3215-C044   | 1:191      |
| 2   | Shoulder lift       | ST-3215-C001   | 1:345      |
| 3   | Elbow flex          | ST-3215-C044   | 1:191      |
| 4   | Wrist flex          | ST-3215-C046   | 1:147      |
| 5   | Wrist roll          | ST-3215-C046   | 1:147      |
| 6   | Gripper             | ST-3215-C046   | 1:147      |
All six follower joints take the same 1:345 servo: C001 in the 7.4 V kit, or C018/*C047* in the 12 V kits.

```bash
> lerobot-find-port
> lerobot-setup-motors --robot.type=so101_follower --robot.port=COM5
> lerobot-setup-motors --teleop.type=so101_leader --teleop.port=COM5
```

> [!Important] 
> Connect cables to all servos in advance. 
> The script set follower & leader motor IDs from Gripper(6) down to Shoulder Pan(1)


## Assemble Follower
1.  Connect the cable to shoulder motor
2. Fit the upper horn to motor 1 and secure its center with one *M3×6*
> [!note] one horn has teeth. The other doesn't
3. 

