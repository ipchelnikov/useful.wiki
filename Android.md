## Repo

**Init and sync repo**
```bash
# Init
repo init --manifest-url=<manifest__url> --manifest-name=xxxxx.xml --manifest-branch=xxxxx --repo-url=<repo_url> --repo-branch=master
# Sync the repository
repo --trace sync --network-only --jobs=4 --current-branch --no-tags
repo --trace sync --detach --local-only --jobs=4 --current-branch --no-tags
```

**Create a manifest file out of the current source tree**
```
repo manifest -r -o my-manifest.xml
```

## Build commands

Specifying what to build from the source tom directory
```bash
. build/envsetup.sh
lunch <target>
```

**Seeing the actual commands used to build the software**

`mm -j16 showcommands `

**Build Macros and functions**

`croot` - change directory to the top of the tree

`m` - execute 'make' from the top of the tree (even if your current directory is somewhere else)

`mm` - builds all of the modules in the current directory

`mmm <dir1> ...***` - Builds all of the modules in the supplied directories, but not their dependencies

`mma` - Builds all of the modules in the current directory, and their dependencies

_For more info about Android build tools go here: https://elinux.org/Android_Build_System_

## Fastbooting

```bash
fastboot flash <partition> <image>

## cleanup device
fastboot -w
fastboot erase misc
```

## ADB

**Disable verity**
```bash
adb connect <ip_addr>
adb root
adb disable-verity
```

**Remote debugging over ADB**
```bash
gdbclient.py -p <pid_id>
```

## Logging

**Logcat**
```bash
logcat -c # Clear logcat
logcat -p # Print current buffer and exit
```

**Kernel logs**
```bash
dmesg
# Or
cat /dev/kmsg
```