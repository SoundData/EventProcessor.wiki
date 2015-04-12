# Building on Mac

0. Make sure the latest version of [Xcode](https://developer.apple.com/xcode/downloads/) is installed from the App Store.
1. Get the [0MQ source](http://download.zeromq.org/zeromq-4.0.5.tar.gz).
2. Build it:

```bash
./configure --enable-static
make
sudo make install
```

This will put the 0MQ libraries into `/usr/local/lib` and the 0MQ headers into `/usr/local/include`. We will need to reference these in the Xcode project later.

3. Get the C++ 0MQ header [zmq.hpp](https://github.com/zeromq/cppzmq/blob/master/zmq.hpp). Put it in `/usr/local/include`. You may need to `sudo cp` it into there from a terminal.
4. Open Xcode and make a new Command Line Project.
5. Add all of the files from the EventProcessor folder of this repository into the project.
6. In the Project Settings of Xcode, add `/usr/local/lib` to the **Library Search Paths** and add `/usr/local/include` to the **Header Search Paths** or the **Include File Paths** or something like that.
7. Switch to the Build Phases tab of the Project Settings page in Xcode. Add the file `/usr/local/lib/libzmq.a` to the **Link Binary With Libraries** Build Phase.
8. <kbd>⌘</kbd>+<kbd>B</kbd> to build



8a. Resolve the build errors that will inevitably arise due to steps that I've forgotten.