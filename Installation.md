## Update system
```
sudo apt update
sudo apt upgrade -y
```
## Install system packages
```
sudo apt install python3-picamera2 --no-install-recommends
sudo apt-get install git 
```
## Create venv
```
python -m venv picamera --system-site-packages
source picamera/bin/activate
```
## Install python libs
```
pip install tornado pillow
```
## Clone repo
```
git clone https://github.com/caternuson/rpi-camera-zero.git
```
## Run server
```
cd rpi-camera-zero
python picam.py
```