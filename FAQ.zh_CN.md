# FAQ

## 怎样让 otunnel 在后台运行

参考： [希望能够自动后台，或者把后台用法写上](https://github.com/ooclab/otunnel/issues/5)

考虑到 golang 的特性，和容器的现状。我们没有做 daemon 努力。
目前，保持后台运行的方式很简单，有多个：

1. otunnel ... >> otunnel.log 2>&1 & 即可，无需 nohup
2. screen / tmux
3. supervisord
4. docker
5. systemd
