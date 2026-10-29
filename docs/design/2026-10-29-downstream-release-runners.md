# Downstream release runners

[简体中文](./2026-10-29-downstream-release-runners.zh-CN.md)

## Problem

CLI publication fans out into concurrent VSCode, SDK, desktop, managed-runtime,
OSS, Chrome and finalization jobs. Hosted queue delays recur at each stage.
The main release optimization alone does not remove those waits.

## Design

Reuse ECS_RELEASE_HOST_RUNNER_ENABLED and ecs-qwen-release-host. Require Linux
x64 for SDK integration, target-specific VSCode builds and the existing x64 OSS uploader.
Keep default hosted execution when the switch is unset. Do not create a pool
per workflow or serialize independent releases with a global concurrency group:
GitHub replaces older pending runs in such groups. A small isolated pool can
queue independent jobs normally. Size it from actual queue and execution times;
one runner slot does not make downstream work intrinsically serial.

Before checkout, fetch the initializer from the immutable workflow revision
using the job token, outside the persistent workspace. Validate and clean the
workspace, then isolate Git, npm, gh, Docker and Maven state in runner temp.
Use preinstalled Node 22, job-local npm/OSS tools and a bounded JDK setup.
Release credentials must never run on hosts shared with untrusted PR jobs.
A label alone is not a security boundary; enabling requires isolated machines.

Route VSCode prepare/publish and Linux builds, finalize, three OSS syncs,
desktop publication, managed-runtime publication, Chrome build/publication and
GHCR builds to this pool. Keep already migrated read-only preparation jobs.
Keep macOS/Windows builds and desktop Ubuntu 22.04 native builds on their
existing runners to preserve signing, toolchains and glibc compatibility.

SDK uses an optional ECS producer and its existing hosted publisher. YAML
anchors share the build steps with the single-job hosted fallback, so disabling
ECS adds no hosted queue. Pin the producer source SHA and transfer the final npm
tarball, including its versioned manifest, in a same-run artifact. Return release
metadata through job outputs.
After tests, restore the selected CLI and its metadata before packing without
lifecycle scripts. Publish exactly that tarball without scripts and with npm
provenance on hosted. Retry identical npm bytes safely; reject different bytes.
Keep dry-run side-effect-free and report producer failures independently.

Manual Python/Java SDK publishers and the mixed Live Host npm publisher are not
CLI release fanout migrations. Their platform/authentication contracts remain
unchanged; Live Host OSS sync is included. Do not move npm provenance publishers
to ordinary self-hosted runners.

## Validation and rollout

Update workflow contract tests and add initializer/tarball fixtures. Run
workflow lint, focused tests, build, typecheck and bundle. Review the full diff.
No real publication, runner mutation or switch enablement is part of this local
change. Deployment requires x64 capacity, isolated release hosts, Node 22,
Docker/QEMU/Buildx for SDK/image builds, Java 21/Maven for managed runtime and a
real Actions dry-run. Native desktop migration needs a compatible image first.

## Affected files

Release workflows under .github/workflows, shared scripts under .github/scripts,
workflow tests under scripts/tests, and the workflow size baseline.

## Open questions

Available isolated x64 capacity and live dry-run results are operational checks;
there is no automatic hosted fallback after an enabled ECS job starts failing.
