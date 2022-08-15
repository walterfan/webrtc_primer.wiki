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