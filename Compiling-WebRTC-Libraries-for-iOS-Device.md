Adapted from: http://ninjanetic.com/how-to-get-started-with-webrtc-and-ios-without-wasting-10-hours-of-your-life/

~~~~
cd workspace
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH=<path_to_depot_tools>:$PATH
mkdir webrtc
cd webrtc
gclient config --name src http://webrtc.googlecode.com/svn/trunk
echo "target_os = ['ios']" >> .gclient
gclient sync --force

export GYP_GENERATORS="ninja"
export GYP_DEFINES="build_with_libjingle=1 build_with_chromium=0 libjingle_objc=1 OS=ios target_arch=armv7"
export GYP_GENERATOR_FLAGS="$GYP_GENERATOR_FLAGS output_dir=out_ios"
export GYP_CROSSCOMPILE=1

cd src
gclient runhooks
ninja -C out_ios/Release-iphoneos AppRTCDemo
~~~