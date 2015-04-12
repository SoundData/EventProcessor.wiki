# Building on Mac

0. Make sure the latest version of [Xcode](https://developer.apple.com/xcode/downloads/) is installed from the App Store.
1. Get the [0MQ source](http://download.zeromq.org/zeromq-4.0.5.tar.gz).
2. Build it:

`./configure --enable-static
make
sudo make install`

This will put the 0MQ libraries into `/usr/local/lib` and the 0MQ headers into `/usr/local/include`. We will need to reference these in the Xcode project later.

3. Open Xcode and make a new Command Line Project.
4. Add all of the 