You can compile a daemon for Ubuntu 16.04 using the following instructions.

**Update your Ubuntu machine.**

`sudo apt-get update`

`sudo apt-get upgrade`

**Install the dependencies to compile from source code.**

`sudo apt-get install build-essential libssl-dev libdb-dev libdb++-dev libboost-all-dev git libssl1.0.0-dbg`

`sudo apt-get install libdb-dev libdb++-dev libboost-all-dev libminiupnpc-dev libminiupnpc-dev libevent-dev libcrypto++-dev libgmp3-dev`

**Create a directory for the source code.**

`mkdir source_code`

`cd source_code`

**Clone the repository using git**

`git clone https://www.github.com/giftcoinofficial/gift-source.git`

**Go to the src directory of your source code.**

`cd gift-source`

`cd src`

**Execute the following command to compile the daemon.**

`make -f makefile.unix RELEASE=1`

**The compiling will take about 30 minutes depending on your system.**

**Your compiled daemon named giftd can be found in the src folder when compiling is finished.**

