# How to Compile libxayagame in Ubuntu

In this tutorial, we'll compile libxayagame in Ubuntu so that we can use it in other tutorials and even in our own games. 

This tutorial assumes **a fresh install of Ubuntu 18.04.02 (Bionic Beaver)**. You can get a [VirtualBox VM of that here](https://www.osboxes.org/ubuntu/).

If you use a different Linux distribution, the following may require you to tweak some portions or to use a different installation method. 

If you have troubles, check Trouble Shooting at the end of this tutorial for some possible answers. Otherwise, YPSEIYF (Your Preferred Search Engine Is Your Friend). 

# All Work Done in a Terminal

Note that we'll be working exclusively in a terminal. Open one now. 


# Navigate to Downloads

In your terminal, `cd` to your Downloads folder. We'll work in there. If you choose another folder, just remember that our assumption here is that you're in Downloads, so adjust as required. Navigate there now.

	cd ~/Downloads


# Get Dependencies

There are many dependencies for libxayagame and/or the libraries that it uses. Some of them must be installed from source code. Here we will install those dependencies and link to sources for assistance. 

We will need:

Some prerequisites.

1. build-essential
1. autoconf-archive
1. cmake-curses-gui
1. libtoolize
1. pkg-config

Other dependencies.

1. Public dependencies of libxayagame 
	1. libjsoncpp-dev
	1. libjsonrpccpp-dev 
	1. libjsonrpccpp-tools
	1. libzmq3-dev **<<< May need to build from source**
	1. libsqlite3-dev
	1. liblmdb-dev
1. Private dependencies of libxayagame
	1. libgoogle-glog-dev
	1. libssl-dev
	1. libzmq **<<< Must build from source**
1. Other private dependencies
	1. libgflags-dev  **<<< May need to build from source**
	1. gtest **<<< Must build from source** 
	1. gflags
1. Miscellaneous dependencies
	1. protobuf
	1. gmock **<<< Goddamn nightmare to get this fucker working - may not be needed - absorbed into gtest**

We'll do those all below. 


# build-essential

This is a prerequisite. Type this in your terminal:

	sudo apt-get install build-essential

When you are prompted as follows:

	Do you want to continue? [Y/n]

Answer with "Y". This will be the same for many others below, so we won't repeat this step. 


# autoconf-archive

We'll need this later on. If it's not installed on your system, install it now. 

	sudo apt-get install autoconf-archive

# cmake-curses-gui

This is required for gflags.

	sudo apt-get install cmake-curses-gui

# libtoolize

	sudo apt-get install libtool

# pkg-config

	sudo apt-get install pkg-config

# JSON Libraries and Tools

Install some JSON libraries. This is how we communicate.

	sudo apt-get install libjsoncpp-dev
	sudo apt-get install libjsonrpccpp-dev 
	sudo apt-get install libjsonrpccpp-tools

**Source Code:**

- https://github.com/open-source-parsers/jsoncpp
- https://github.com/cinemast/libjson-rpc-cpp/


# Install ZeroMQ

	sudo apt-get install libzmq3-dev

uuid-dev ??? < -- got no warnings - should be good???

**Source Code:**

- https://github.com/zeromq/libzmq
- https://github.com/zeromq/cppzmq

# Install SQLite

	sudo apt-get install libsqlite3-dev

# Install LMDB

	sudo apt-get install liblmdb-dev

**Source Code:**

- https://github.com/LMDB/lmdb
- http://www.openldap.org/software/repo.html

# Install glog

	sudo apt-get install libgoogle-glog-dev

**Source Code:**

- https://github.com/google/glog


# Install OpenSSL

	sudo apt-get install libssl-dev

**Source Code:**

- https://github.com/openssl/openssl


# Install gflags

You cannot use `sudo apt-get install libgflags-dev` because it does not include `pkg-config`. 

**You must build from source.** 

Refer to the official instructions here:

https://github.com/gflags/gflags/blob/master/INSTALL.md

Once you've completed that, return back here and continue. 


**Source Code:**

- https://github.com/gflags/gflags


# Install gtest

Installing gtest only installs the source files. You must then compile the code yourself. The following instructions are from here:

https://www.eriksmistad.no/getting-started-with-google-test-on-ubuntu/

	sudo apt-get install libgtest-dev
	sudo apt-get install cmake # install cmake
	cd /usr/src/gtest
	sudo cmake CMakeLists.txt
	sudo make
	sudo cp *.a /usr/lib

When you compile libxayagame, it must know where to look for gtest. 
	
	export GTEST_CFLAGS="/usr/src/gtest"
	export GTEST_LIBS="/usr/src/gtest"

You can also enter the location of the gtest libraries into `/etc/environment`. 

	sudo -H gedit /etc/environment

Copy and paste the following on a new line.

	GTEST_CFLAGS="/usr/src/gtest"
	GTEST_LIBS="/usr/src/gtest"

Save the file and exit. 

Note: Installing gtest also installs gmock. 

**Source Code:**

- https://github.com/google/googletest

# Install protobuf

The last item on our checklist prior to libxayagame is protobuf.

However, **we must build it from source**. 

It will take quite some time to compile, so get a beverage and a book to read, or [perhaps a YouTube video](https://www.youtube.com/channel/UCUbYY8pe-xKkvNB3fr0AENw/featured) to otherwise keep yourself occupied/entertained. 

In your browser or with wget, download a "cpp" bundle (there are other versions, such as "csharp" and "java", but we're using C++, so make certain to get the proper "cpp" download), such as "[protobuf-cpp-3.7.0-rc-3.tar.gz](https://github.com/protocolbuffers/protobuf/releases/download/v3.7.0-rc.3/protobuf-cpp-3.7.0-rc-3.tar.gz)" from this page:

https://github.com/protocolbuffers/protobuf/releases

Extract the contents of the file into `~/Downloads/protobuf/` and navigate into that folder in your terminal (above we left off in /usr/src/gtest). 

	cd ~/Downloads/protobuf

Compile it.

	sudo ./configure
	sudo make
	sudo make check
	sudo make install
	protoc --version

And now... on to libxayagame!

**Source Code:**

- https://github.com/protocolbuffers/protobuf/


# Install libxayagame

We've not got all our dependencies installed and ready. It's time to get started with libxayagame!


Clone the libxayagame repository there and then navigate into it. 

	cd ~/Downloads/libxayagame
	git clone https://github.com/xaya/libxayagame.git
	./autogen.sh && ./configure && make && sudo make install
	sudo ldconfig


**Source Code:**

- https://github.com/xaya/libxayagame


# CONGRATULATIONS! 

Congratulations! You've just built your own GSP using libxayagame. You can now proceed on to the Hello World in C++ tutorial where we'll put libxayagame to good use! 














































