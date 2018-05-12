You can compile a wallet for Ubuntu 16.04 using the following instructions.

**Install following packages for Ubuntu**

`sudo apt-get install qt5-default qt5-qmake qtbase5-dev-tools qttools5-dev-tools build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl-dev libdb++-dev`

**Go to main folder of the source code**

`cd gift-source`

**Execute the following commands**

`qmake`

`make`

**The compiling will take around 30 minutes depending on your system.**

**Your executable wallet will be named gift-qt can be found on the main source code folder when compiling is finished**