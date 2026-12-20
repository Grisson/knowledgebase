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

## Install Softwares 
### Install from LeRobot Source
```bash
# install python 3.12
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install -y python3.12 python3.12-venv python3.12-dev
```
During the python 3.12 installation, I got an error following error.
```text
Unpacking libpython3.12-stdlib:amd64 (3.12.16-1+resolute1) over (3.12.3-1ubuntu0.17)…
dpkg: error processing archive /var/cache/apt/archives/libpython3.12-stdlib_3.12.16-1+resolute1_amd64.deb (--unpack):
 trying to overwrite '/etc/python3.12/sitecustomize.py', which is also in package libpython3.12-minimal:amd64 (3.12.3-1ubuntu0.17)
dpkg-deb: error: paste subprocess was killed by signal (Broken pipe)
Errors were encountered while processing:
 /var/cache/apt/archives/libpython3.12-stdlib_3.12.16-1+resolute1_amd64.deb
Error: Sub-process /usr/bin/dpkg returned an error code (1)
```
Claude thinks the root cause is 
```text
This is a packaging conflict, not a broken system. You already had Ubuntu's own Python 3.12.3 installed, and the PPA's 3.12.16 moved `/etc/python3.12/sitecustomize.py` from one sub-package (`libpython3.12-minimal`) to another (`libpython3.12-stdlib`). dpkg unpacked the new `stdlib` before upgrading the old `minimal`, saw the file claimed by both, and stopped halfway.
```

```bash
sudo apt -o Dpkg::Options::="--force-overwrite" --fix-broken install
sudo apt install -y python3.12 python3.12-venv python3.12-dev

cd ~/lerobot && rm -rf .venv
python3.12 -m venv .venv && source .venv/bin/activate
pip install -U pip && pip install -e ".[all]"
```

```bash
# install ffmpeg
sudo apt install -y ffmpeg
```

### Install LeRobot UI
```bash
python3.12 -m venv ~/lelab
source ~/lelab/bin/activate
pip install -U pip
pip install "git+https://github.com/huggingface/leLab.git"
lelab
```
