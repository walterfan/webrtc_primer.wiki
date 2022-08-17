# Build FAQ
## How to build WebRTC library
see https://webrtc.github.io/webrtc-org/native-code/development/, take ubuntu as example

1) install depot tools
see http://dev.chromium.org/developers/how-tos/install-depot-tools

```
mkdir -p /opt/webrtc
cd /opt/webrtc
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH=/opt/webrtc/depot_tools:$PATH
```

2) Get webrtc code

Create a working directory, enter it, and run fetch webrtc:

```
cd /opt/webrtc
mkdir webrtc-checkout
cd webrtc-checkout
fetch --nohooks webrtc
gclient sync
```

3) Install deps

```
cd /opt/webrtc/webrtc-checkout/src
./build/install-build-deps.sh
```

4) build
```
gn gen out/Default
ninja -C out/Default
```

# How to run the peerconnection example

1) install vnc server 

refer to https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-20-04

```
# select any one of display manager when prompt selection
sudo apt install xfce4 xfce4-goodies
sudo apt install tightvncserver
```

2) make configuration
```
mv ~/.vnc/xstartup ~/.vnc/xstartup.bak
vim ~/.vnc/xstartup
```

the configuration file like

```
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```
3) then start vnc server
* start it and input vnc password

```
vncserver
```

4) start server

5) start client via vnc client

