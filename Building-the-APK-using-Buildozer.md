**- THIS IS WORK IN PROGRESS – DOES NOT WORK YET –**
- Download and install [https://multipass.run/](https://multipass.run/), 
  on macOS: `brew install --cask multipass`

- Boot your instance using
  `multipass launch 22.04  -n brainbow-bubb -c 2 -m 4G -d 50G`
  
- Run your instance using 
  `multipass shell brainbow-bubb`


- Then

```
sudo apt-get update
sudo apt-get install -y ubuntu-desktop xrdp
sudo apt-get install -y libssl-dev make zlib1g-dev zip unzip git zip unzip openjdk-17-jdk autoconf libtool pkg-config zlib1g-dev libncurses5-dev libncursesw5-dev libtinfo5 cmake libffi-dev libssl-dev
sudo apt-get install -y python3.10 python3.10-dev python3-pip python3-virtualenv
```

- Then

```
virtualenv -p python3.10 env
. ./env/bin/activate
```



- Get the sources and install dependencies 

```
git clone https://github.com/Bitcoin-Brainbow/Brainbow.git
cd Brainbow/
pip install -r new_requirements.txt
pip install -e .
```

- Run buildozer
`buildozer -v android debug`




# Troubleshooting, errors and fixes:
```
=======================================] 100% Unzipping... android-13/renderscr
# Check that aidl can be executed
# Search for Aidl
# Run '/home/ubuntu/.buildozer/android/platform/android-sdk/build-tools/33.0.0/aidl'
# Cwd None
# Aidl cannot be executed
#
# You might have missed to install 32bits libs
# Check https://buildozer.readthedocs.org/en/latest/installation.html
#
# Check configuration tokens
``` 


"Aidl cannot be executed"

```
sudo apt install aidl
which aidl
rm  /home/ubuntu/.buildozer/android/platform/android-sdk/build-tools/33.0.0/aidl
ln -s /usr/bin/aidl  /home/ubuntu/.buildozer/android/platform/android-sdk/build-tools/33.0.0/aidl
```
See, [https://github.com/kivy/buildozer/issues/984#issuecomment-617657860](https://github.com/kivy/buildozer/issues/984#issuecomment-617657860)