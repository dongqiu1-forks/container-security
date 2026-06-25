# Chapter 3 — Control Groups: Practice Summary

## What We Did

### 1. Explored the cgroup filesystem
- Navigated to `/sys/fs/cgroup` as root.
- Confirmed available controllers: `cpuset cpu io memory hugetlb pids rdma misc`.

### 2. Created a custom cgroup and applied memory limits
- Created cgroup `tokyu` via `mkdir /sys/fs/cgroup/tokyu`.
- Set `memory.max = 100000` (kernel rounded to `98304` due to page-size alignment).
- Moved a second shell (PID 140548) into the cgroup via `cgroup.procs`.
- Result: that shell was severely restricted in memory, making even basic commands fail.

### 3. Observed Docker's cgroup integration
- Ran `docker run -d alpine sleep 1000`.
- Found the corresponding cgroup at:  
  `system.slice/docker-<full-container-id>.scope`
- Confirmed that Docker automatically creates a cgroup per container, mapping directly to kernel cgroup v2.

### 4. Contained a fork bomb with PID limits
- Reset `memory.max` to `max`, then set `pids.max = 20` on the cgroup.
- Added the current shell to the cgroup and ran the fork bomb: `:(){ :|:& };:`.
- Observed `bash: fork: retry: Resource temporarily unavailable` — kernel blocked further forks.
- Verified with `pids.peak = 20` (limit was hit) and `pids.events max = 280` (280 fork attempts were denied).
- Killed the cgroup from a separate terminal using `echo 1 > /sys/fs/cgroup/tokyu/cgroup.kill`.

### 5. Fork bomb inside a Docker container
- Ran `docker run --pids-limit 20 --name forkbomb -it ubuntu`.
- Executed the same fork bomb inside the container.
- Container hit its PID ceiling immediately; host was unaffected.
- Stopped the container cleanly with `docker stop forkbomb` from the host.
- Container exit code 137 confirmed it was killed by signal (SIGKILL).

---

## Key Takeaways

| Concept | Lesson |
|---|---|
| cgroup v2 filesystem | Cgroups are managed as directories under `/sys/fs/cgroup`; limits are plain files |
| Page-size rounding | Memory limits are rounded to the nearest page boundary (e.g. 100000 → 98304) |
| `pids.current` is a live value | It shows the current count, not the peak — use `pids.peak` for the high-water mark |
| `pids.events` | Tracks how many fork attempts were blocked by the PID limit |
| Docker = thin cgroup wrapper | `--pids-limit` and other Docker resource flags are direct mappings to kernel cgroup controls |
| `cgroup.kill` | Writing `1` to this file kills all processes in the cgroup instantly |
| Fork bomb containment | A `pids.max` cap limits a fork bomb's blast radius to one cgroup, protecting the rest of the system |
