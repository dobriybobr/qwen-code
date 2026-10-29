# 下游发布 runner

[English](./2026-10-29-downstream-release-runners.md)

## 问题

CLI 发布后会并行触发 VSCode、SDK、Desktop、Managed Runtime、OSS、Chrome
和收尾任务，每个阶段都可能重新排 hosted 队列。主流程优化不能消除这些等待。

## 设计

复用 ECS_RELEASE_HOST_RUNNER_ENABLED 和 ecs-qwen-release-host。SDK 集成、
目标平台限定的 VSCode 构建及现有 x64 OSS 工具要求 Linux x64。开关未设置时保持 hosted。
不按 workflow 建池，也不通过全局 concurrency 串行独立发布：GitHub 会替换该组
更早的 pending run。少量隔离机器可以正常排队，容量按实际等待及执行时间调整；
一个 runner 槽位不会让下游依赖关系变成串行。

checkout 前，使用任务 token 从固定 workflow revision 下载初始化脚本到工作区外。
校验并清空工作区，在 runner temp 隔离 Git、npm、gh、Docker 和 Maven 状态。
使用预装 Node 22、任务私有 npm/OSS 工具及有超时的 JDK 安装。
发布凭据不能运行在与不可信 PR 共享的机器上；label 本身不是安全边界，启用前
必须有隔离机器。

迁移 VSCode prepare/publish 和 Linux 构建、finalize、三个 OSS 同步、Desktop
发布、Managed Runtime 发布、Chrome 构建和发布、GHCR 构建。已迁移的只读
prepare 保持现状。macOS/Windows 及 Desktop Ubuntu 22.04 原生构建保留现有
runner，维持签名、工具链和 glibc 兼容。

SDK 增加可选 ECS producer，保留 hosted publisher。用 YAML anchor 共用构建
步骤和单任务 hosted 回退路径，禁用 ECS 时不增加 hosted 排队。固定 producer
源码 SHA，在同一次运行的 artifact 中交接包含版本化 manifest 的最终 npm
tarball，通过 job outputs 返回版本信息。测试后重新复制所选 CLI 并写入元数据，禁止打包生命周期脚本。hosted
禁用脚本并带 npm provenance 发布这个确切包。重试时跳过已发布的相同字节，
拒绝不同字节。dry-run 不写外部状态，构建失败由独立任务上报。

手动触发的 Python/Java SDK 及混合 npm 发布的 Live Host publisher 不属于本次
CLI 发布下游迁移，保留平台及认证契约；Live Host OSS 同步包含在内。
普通 self-hosted 不承接 npm provenance publisher。

## 验证与上线

更新 workflow 契约测试，增加初始化和 tarball fixture，运行 workflow lint、
定向测试、build、typecheck、bundle，审查完整 diff。本地修改不执行真实发布、
修改 runner 或启用开关。上线前需要隔离的 x64 容量、Node 22、SDK/镜像构建的
Docker/QEMU/Buildx、Managed Runtime 的 Java 21/Maven，以及真实 Actions
dry-run。Desktop 原生迁移先需要兼容镜像。

## 涉及文件

.github/workflows 发布流程、.github/scripts 共用脚本、scripts/tests 的
workflow 测试及 workflow 大小基线。

## 待确认

隔离 x64 容量和实际 dry-run 结果由上线验收确认；已启用的 ECS 任务失败后不
自动切回 hosted。
