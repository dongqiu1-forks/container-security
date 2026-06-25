# Chapter 4 Practice Summary: `no-new-privileges`

This practice demonstrated how Linux privilege escalation can still happen inside a container even when the process starts as a non-root user.

## What was proven

- The image creates `myuser` as the default runtime user.
- A copied shell binary (`/tmp/mybash`) was marked setuid (`chmod 4755`).
- Running the container normally keeps the session unprivileged (`uid=1001`, no root effective UID).
- Running the same binary with `-p` preserved privileges and escalated to `euid=0` (root).
- Enabling Docker `--security-opt no-new-privileges` blocked that escalation path.

## Core security lesson

Running as non-root **by itself is not enough**. If setuid/setgid paths exist, a process may still gain elevated privileges unless `no-new-privileges` is enforced.

## Practical takeaway

For defense-in-depth, combine:

1. Non-root container users
2. Removal/avoidance of setuid binaries where possible
3. Runtime hardening with `--security-opt no-new-privileges`

## Validation pattern used in this lab

- `id` and `whoami` without `-p` → stays `myuser`
- `id` and `whoami` with `-p` → becomes effective root
- `id` and `whoami` with `--security-opt no-new-privileges` + `-p` → stays `myuser`

This confirms `no-new-privileges` prevents privilege escalation via setuid behavior in this scenario.
