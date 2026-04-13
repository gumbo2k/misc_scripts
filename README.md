# misc_scripts

## fio_measure_device.sh

Measures IOPS (4K random access) and throughput (1M sequential) for single-client and multi-client loads.


## get_cpu_number.sh

Checks various ways and sources of detecting the CPU number:
* `getconf`
* `nproc`
* `sysctl`
* `lscpu`

Also checks for cgroup settings that show the cpu limitations inside containers:
* `/sys/fs/cgroup/cpu/cpu.cfs_quota_us`
* `/sys/fs/cgroup/cpu.max`

## ssh-multi.sh

Runs multiple ssh sessions in tmux panes and transmits keyboard input into all those sessions.
Based on a script by D.Kovalov https://dmytro.github.io/2012/10/31/ssh-multi.html I only slightly improved
the behaviour in case have multiple tmux sessions.

### Example usage

#### open ssh sessions with different usernames
You can use the same `user@host` syntax as with pure ssh
```
ssh-multi.sh root@server1.example.com nonroot@server2.example.com user@192.168.0.100
```
#### using shell expansion

Connect simultaneously to 
* `www.development.example.com`
* `www.staging.example.com`
* `www.example.com`

```
ssh-multi.sh ubuntu@www{.development,.staging,}.example.com
```
