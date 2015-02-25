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
~~~