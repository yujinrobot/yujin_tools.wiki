## Overview

We have two wrappers around `wstool` and `catkin_xxx` to help setup builds. I did this because ros currently doesn't have anything yet to help much in three different cases:

1. Multiple underlays
2. Handling the increasing number of cmake variables
3. Cross compiling

## Installation

```
> sudo pip install -U yujin_tools
```

## Quick Start

```
# Populate sources from http
> yujin_init_workspace rocon https://raw.github.com/robotics-in-concert/rocon_concert/hydro-devel/rocon.rosinstall
# From file
> yujin_init_workspace rocon rocon.rosinstall
# From our rosinstall database at https://github.com/yujinrobot/yujin_tools/blob/master/pip/yujin_tools/rosinstalls/groovy.yaml
> yujin_init_workspace rocon rocon
# OR if the default track is not groovy
> yujin_init_workspace --track=groovy rocon rocon
# OR if you want to set the default track first
> yujin_init_workspace --get-default-track
hydro
> yujin_init_workspace --set-default-track=groovy
> yujin_init_workspace rocon rocon
```

Key concept here is the creation of a parallel build directory - alot of customisation goes into this build directory, hence the sepearate `yujin_init_build` command. Some other examples instead of the above:

```
> cd rocon
# A regular debug build
> yujin_init_build debug
# Create a build configured for release
> yujin_init_build --release release
# Install to a non-default location
> yujin_init_build --install=/opt/yujin/groovy debug
# Be bad and turn the workspace into a build directory (stops you having multiple parallel build dirs)
> yujin_init_build .
```

## Conveniences

The yujin init build function sets up our usual `gnome-terminal`, `konsole` and `eclipse` launch scripts. These source the devel workspace's `setup.bash` if it is ready, otherwise they just source the default `/opt/ros/groovy/setup.bash` to give access to catkin.

In each directory there is also a `Makefile`. Type make help to see your build options.

## Underlays

If you want to modularise your workspaces you can set up underlays to the current workspace. Example below assumes I've got the usual rosinstalls floating around in ~, but url's could also be used.

```
> yujin_init_workspace ~/ecl ecl.rosinstall
> yujin_init_workspace ~/kobuki kobuki.rosinstall
> yujin_init_workspace ~/turtlebot turtlebot.rosinstall
> cd ~/ecl
> yujin_init_build debug
> cd ~/kobuki
> yujin_init_build --underlays="~/ecl/debug/devel" .
> cd ~/turtlebot
> yujin_init_build --underlays="~/kobuki/debug/devel;~/ecl/debug/devel" .
```

You can also underlay to the individual or even a shared install space rather than the devel spaces.

```
> yujin_init_workspace ~/ecl ecl.rosinstall
> yujin_init_workspace ~/kobuki kobuki.rosinstall
> cd ~/ecl
> yujin_init_build --install=/opt/yujin/groovy debug
> cd ~/kobuki
> yujin_init_build --install=/opt/yujin/groovy --underlays="~/ecl/debug/devel" debug
> cd ~/turtlebot
> yujin_init_build --underlays="/opt/yujin/groovy" debug
```

## Other Notes

**Rosinstalls**

Previously, we used to fix fuerte or groovy information in the rosinstalls. e.g.

```
[
{'setup-file': {'local-name': '/opt/ros/groovy/setup.sh'}},
{'other': {'local-name': '/opt/ros/groovy/share/ros'}},
{'other': {'local-name': '/opt/ros/groovy/share'}},
{'other': {'local-name': '/opt/ros/groovy/stacks'}},
{'git': {'local-name': 'rocon_multimaster', 'version': 'master', 'uri':'https://github.com/robotics-in-concert/rocon_multimaster.git'}},
{'git': {'local-name': 'rocon_msgs', 'version': 'master', 'uri': 'https://github.com/robotics-in-concert/rocon_msgs.git'}}
]
```

This is no longer needed. `wstool` is purely concerned about source directories and source directories only, so it should now be:

```
[
{'git': {'local-name': 'rocon_multimaster', 'version': 'master', 'uri':'https://github.com/robotics-in-concert/rocon_multimaster.git'}},
{'git': {'local-name': 'rocon_msgs', 'version': 'master', 'uri': 'https://github.com/robotics-in-concert/rocon_msgs.git'}}
]
```

If you think about it, this makes sense. Suppose you want to native and cross-compile - the same sources should be usable, but `/opt/ros/groovy` is totally not usable for the cross compile. Such configuration should be in the build directory, not the source directory. Also note - the former rosinstall file is no longer compatible with newer versions of `wstool`.

## Cross Compiling

Basic idea is to create a mini-repo of cmake toolchain and platform modules, and then list/bring them in when calling `yujin_init_build`.

Awaiting a bugfix on `catkin_make`: https://github.com/ros/catkin/issues/376

```
# List available toolchain and platform modules
> yujin_init_build --list-toolchains
> yujin_init_build --list-platforms
```

```
> yujin_init_workspace ecl ecl.rosinstall
> cd ecl
# Native build
> yujin_init_build debug
> cd debug
> make build
> cd ..
# Arm build (moves cmake modules into the parallel build directory)
> yujin_init_build --toolchain=arm-linux-gnueabi --platform=Arm1176jzf-s arm
# Finally compile as usual
> cd arm
> make build
```