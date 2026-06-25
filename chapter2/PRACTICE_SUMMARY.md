# Chapter 2 Practice Summary

This practice covered two core Linux security ideas used in container security:

1. `setuid` execution context changes
2. Linux capabilities as fine-grained privileges

## What We Practiced

You validated that a normal executable copy (`mysleep`) runs as your own user, then changed it to a root-owned `setuid` executable and observed the process running as `root`.

You also completed the capabilities checks:

- `getcap $(which ping)` showed file capabilities on `ping` (`cap_net_raw=ep`)
- `getpcaps <pid>` showed effective/permitted capabilities of a running process
- `getpcaps $$` showed your shell had no special capabilities (`=`)

## Key Takeaways

- `setuid` can elevate execution context when a file is root-owned and has mode `4xxx`.
- File permissions and ownership are a direct security boundary.
- Linux capabilities provide narrower privilege than full root and are often safer than broad elevation.
- A container with an unsafe host mount can create dangerous host artifacts (for example, a root `setuid` binary in `/tmp`).

## Issues Found During Practice

- The command in the chapter text is `ch ~`, which appears to be a typo. The correct command is `cd ~`.

## Cleanup Notes

- Inactive containers were removed.
- The temporary `setuid` artifact `/tmp/sh` required `sudo rm` because it was root-owned in a sticky directory (`/tmp`).

## Practical Security Guidance

- Avoid unnecessary writable host bind mounts.
- Avoid privileged containers unless strictly required.
- Monitor for unexpected `setuid` files on host paths.
- Prefer capabilities over full root where possible.