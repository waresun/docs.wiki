https://source.android.com/source/building.html

Installing the JDK

    $ sudo apt-get update
    $ sudo apt-get install openjdk-8-jdk
    $ sudo update-alternatives --config java
    $ sudo update-alternatives --config javac

for openjdk7 refer to https://askubuntu.com/questions/761127/how-do-i-install-openjdk-7-on-ubuntu-16-04-or-higher

Installing required packages (Ubuntu 14.04)

    $ sudo apt-get install git-core gnupg flex bison gperf build-essential \
      zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 \
      lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache \
      libgl1-mesa-dev libxml2-utils xsltproc unzip

Configuring USB Access

    $ wget -S -O - http://source.android.com/source/51-android.rules | sed "s/<username>/$USER/" | sudo tee >/dev/null /etc/udev/rules.d/51-android.rules; sudo udevadm control --reload-rules

Setting up ccache

    $ export USE_CCACHE=1
    $ export CCACHE_DIR=/<path_of_your_choice>/.ccache
    $ prebuilts/misc/linux-x86/ccache/ccache -M 50G
Put the following in your .bashrc (or equivalent):

    export USE_CCACHE=1