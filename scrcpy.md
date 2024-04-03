## Run scrcpy to device connected to a remote host over SSH

Original instruction doc/tunnels.md: https://github.com/Genymobile/scrcpy/blob/master/doc/tunnels.md#ssh-tunnel

1. Connect to the remote host over SSH using port forwarding
```
ssh -L 5037:localhost:5037 -L27183:localhost:27183 <HOSTNAME>
```

2. Start ADB server in the remote shell
```
adb --kill-server
killall adb
adb -a -P 5037 -s <DEVICE> nodaemon server start
```

3. Run scrcpy in the local PC shell
```
scrcpy --no-audio -m1080 --tunnel-port=27183
```
