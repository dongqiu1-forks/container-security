# Chapter 6 Practice Summary

This practice focused on how container image layers can accidentally preserve secrets, and how to avoid that with build-time secret mounts.

## What We Practiced

You performed two build patterns and compared their security outcomes.

1. Insecure pattern: write secret into an image layer, then delete it later.
2. Safer pattern: use BuildKit secret mount so the secret is only available during the build step.

You validated the insecure behavior with these checks:

- Built the image from the chapter Dockerfile.
- Confirmed `/password.txt` was not present in the running container filesystem.
- Inspected image history and saw the secret-bearing build command.
- Exported the image artifact and searched layer blobs, where the secret content remained recoverable.

You then built the safer image with build secrets:

- Used `docker build --secret id=MY_SECRET,source=secret.txt -t not-sensitive -f secret.Dockerfile .`
- Confirmed the secret is handled as a temporary build mount (`/run/secrets/MY_SECRET`) instead of being added to a layer by default.

## Key Takeaways

- Deleting a secret in a later Dockerfile step does not remove it from earlier image layers.
- Image artifacts can leak secrets through both layer contents and image metadata/history.
- BuildKit secret mounts are the correct pattern for build-time secret usage.
- Build-time secrets and runtime secrets are different concerns and require different mechanisms.

## Common Mistakes to Avoid

- Putting secrets directly in Dockerfile instructions, `RUN` commands, `ARG`, or copied files.
- Printing secret values into logs during build.
- Assuming missing files in a running container means the image is free of sensitive data.

## Runtime Follow-Up

The chapter example addresses build-time secret handling. For runtime secret delivery, use a runtime mechanism (for example, Swarm secrets, Kubernetes Secrets, or read-only mounted secret files in local development).

## Practical Security Guidance

- Never bake credentials, tokens, or passwords into container image layers.
- Treat image history and exported image tar files as sensitive artifacts.
- Add CI checks to detect potential secrets in Dockerfiles and image artifacts before publish.
- Rotate any secret that was ever included in an image layer, even if later removed.
