# Chapter 9 Practice Summary

## What We Practiced

1. Overriding container user ID with an OCI runtime bundle.
2. Preventing setuid privilege escalation with no-new-privileges.
3. Granting a narrow Linux capability to a specific binary.

## Key Lessons

1. Runtime configuration controls process identity.
Editing OCI config changed the container process to run as UID/GID 5000.

2. Protect the runtime control plane.
Anyone who can change low-level runtime settings can change security posture.

3. Setuid can create escalation paths.
A setuid binary can elevate privileges if not constrained.

4. no-new-privileges is a strong mitigation.
Using --security-opt no-new-privileges prevented the setuid privilege gain.

5. Capabilities are safer than full root when used carefully.
A non-root user ran a capability-enabled binary with only cap_net_bind_service.

6. Least privilege should be explicit and narrow.
Only /tmp/mysleep gained the capability; normal binaries stayed unprivileged.

## Evidence From Our Runs

1. UID override demo:
- id -u returned 5000
- id -g returned 5000
- /proc/self/status showed Uid and Gid as 5000

2. add-caps demo:
- Container user was uid=1000 (non-root)
- getcap /tmp/mysleep showed cap_net_bind_service=ep
- Normal sleep process had CapEff: 0000000000000000
- Capability-marked sleep had CapEff: 0000000000000400 (cap_net_bind_service)

## Practical Hardening Takeaways

1. Run containers as non-root by default.
2. Enable no-new-privileges for untrusted workloads.
3. Drop unnecessary capabilities and add only what is required.
4. Restrict who can edit runtime configs or invoke low-level runtimes.
5. Verify security assumptions with commands like id, getcap, and /proc status checks.
