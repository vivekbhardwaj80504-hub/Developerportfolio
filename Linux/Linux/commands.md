# Linux Commands Used (Q1)

| Command | What it does |
|---------|--------------|
| `date` | Shows the current date and time |
| `whoami` | Shows the current logged-in user |
| `hostname` | Shows the computer's name |
| `uname -a` | Shows kernel name, version and architecture |
| `cat /etc/os-release` | Shows the Linux distribution details |
| `pwd` | Prints the current working directory |
| `ls -la` | Lists all files (including hidden) with details |
| `df -h` | Shows disk space in human-readable form |
| `free -h` | Shows RAM usage in human-readable form |
| `uptime` | Shows how long the system has been running |
| `lscpu` | Shows CPU information |
| `ps aux \| head -n 6` | Shows the first running processes |
| `mkdir`, `cd`, `cp`, `mv`, `rm` | Create, move into, copy, move and delete files/folders |
| `chmod +x file.sh` | Makes a script executable |
| `>` and `>>` | Redirect output into a file (overwrite / append) |

## How I generated the system profile
```bash
cd Linux
chmod +x collect_system_profile.sh
./collect_system_profile.sh
cat system_profile.txt
```
