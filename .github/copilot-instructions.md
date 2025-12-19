<!-- Copied/created by GitHub Copilot assistant: concise, actionable guidance for AI coding agents -->
# Copilot / AI agent instructions for this repository

目的
- 帮助 AI 贡献者快速了解此工作区（内核源码 + 运行镜像）、常见工作流以及在哪里运行或测试变更。

总体架构概览
- 本仓库以 Linux 内核相关开发为中心：包含多个内核树与用于 QEMU 启动、测试的用户空间镜像与脚本。
  - `code/linux/`：内核源码副本（主要开发代码库）。
  - `runninglinux/runninglinuxkernel_5.0/`：完整的内核树、boot/rootfs 镜像和用于构建/启动 VM 的脚本。
  - `program/`：常用宿主机工具（交叉 gdb、buildroot 产物等）。

编辑前须知
- 仓库工作流频繁涉及内核重编译与 QEMU 测试；多数变更需要运行 `make` 并在 QEMU 中验证。构建产物（bzImage、vmlinux）位于对应内核树下，例如 `runninglinux/runninglinuxkernel_5.0/arch/...`。

关键工作流示例（可复制粘贴）
- 在 `runninglinux/runninglinuxkernel_5.0/` 下构建 x86_64 内核：
  ```bash
  make debian_defconfig && make -j$(nproc)
  ```
- 使用脚本构建并准备 rootfs（需要 root 权限）：
  ```bash
  sudo ./run_debian_x86_64.sh build_rootfs
  ```
- 启动 x86_64 QEMU（脚本内使用的模式）：
  - 脚本会调用 `qemu-system-x86_64`，并使用 `-kernel arch/x86/boot/bzImage` 与 `-drive file=rootfs_debian_x86_64.ext4`。
- 快速在 arm64 上做 CPU 兼容性测试：
  - 参考并运行 `quick_cpu_test.sh`，该脚本使用 `qemu-system-aarch64 -kernel arch/arm64/boot/Image`。

项目约定与 Patterns
- `runninglinux/runninglinuxkernel_5.0/` 下的脚本会设置 `ARCH`、`INSTALL_MOD_PATH`、`INSTALL_HDR_PATH`、`JOBCOUNT`；新增脚本应遵循相同的环境变量约定。
- 常用的可重复构建配置为 `debian_defconfig`，在脚本中被反复使用以保证一致性。
- rootfs 镜像可能以分片形式存在（`rootfs_debian_x86_64.part*`），脚本会重组这些分片；不要假设始终有单个 tarball。
- QEMU 运行偏好使用 virtio 设备与 9p 共享（`-device virtio-9p-pci` 与 `--fsdev`），脚本中的 flags 是权威参考。

重要文件（定位示例）
- 启动与构建脚本：`runninglinux/runninglinuxkernel_5.0/run_debian_x86_64.sh`、`runninglinux/runninglinuxkernel_5.0/run_rlk_x86_64.sh`
- 快速检查脚本：`quick_cpu_test.sh`、`check_nested.sh`
- 开发/引导用内核树：`runninglinux/runninglinuxkernel_5.0/`

额外注意点（scripts/ 与工具链）
- `code/linux/scripts/` 含大量用于构建、检查与验证内核的辅助脚本（例如 `checkpatch.pl`、`headers_install.sh`、`rust_is_available.sh`、`gdb/` 等）。如果需要添加自动化或变更构建流程，应优先复用这些脚本并参考现有 `Makefile.*` 约定。
- 当需要进行内核级调试或符号解析，优先使用仓库内的 `vmlinux`/`System.map` 与 `program/gdb-multiarch` 或 `program/aarch64-none-linux-gnu-gdb` 来连接 QEMU 的 gdb stub（脚本支持通过 `run_*` 的 `debug` 参数启用 `-s -S`）。示例：
  ```bash
  # 在运行脚本时使用 debug 模式启动 qemu（会启用 gdb stub）
  ./run_debian_x86_64.sh run debug

  # 本地使用交叉 gdb 连接
  program/gdb-multiarch vmlinux
  (gdb) target remote :1234
  ```

工具与 host 环境
- `program/` 包含自带的 `gdb-multiarch`、`aarch64-none-linux-gnu-gdb` 和一个完整的 `Python-3.8.18/` 树，可用于构建或运行依赖的 host-side 脚本。优先使用这些本地工具以避免系统依赖不一致。

AI 代理的行为指南（针对本仓库）
- 优先使用仓库现有的 helper 脚本（`run_*.sh`、`quick_cpu_test.sh`），不要随意替换为不一致的命令行。若需修改流程，更新脚本并提供回归测试步骤。
- 在对内核或脚本做补丁时，附带精确的构建与测试命令（例如 `make debian_defconfig`, `make -j$JOBCOUNT`, `sudo ./run_debian_x86_64.sh build_rootfs`）。
- 避免在没有明确指示的情况下大范围修改内核全局配置或大量源码文件；优先给出小而可验证的补丁。


遇到不明确之处
- 询问目标架构（x86_64 / arm64 / riscv）以及用户是否希望使用仓库脚本或手动 `make` + `qemu`。

补充细节（来自仓库）
- `code/linux/` 是一个完整的内核树副本（包含 `rust/`、`tools/`、`scripts/` 等），适合做内核补丁与功能开发。修改时请保持与 `runninglinux/runninglinuxkernel_5.0/` 的一致性，除非你要维护平行树。
- `program/` 下包含实用 host 工具：`gdb-multiarch`、`aarch64-none-linux-gnu-gdb`（用于远程/交叉调试），以及 `Python-3.8.18` 库。如果需要调试 guest 内核或 userspace，请优先使用这些工具。
- 模块共享：`runninglinux/runninglinuxkernel_5.0/kmodules/README` 描述如何通过 9p 在 VM 中挂载主机共享目录（mount -t 9p -o trans=virtio kmod_mount /mnt），脚本的 `--fsdev` / `-device virtio-9p-pci` 与之配合使用。
- 权限提示：`build_rootfs`、`update_rootfs` 等步骤会挂载 loop 设备或写镜像，需要 root 权限；脚本会在必要处检测并提示 `sudo`。

反馈请求
- 如果示例命令在你的机器上失败，请粘贴完整错误输出及你运行的命令/脚本路径，AI 将据此调整说明或补丁。

---
<!-- End of file -->
