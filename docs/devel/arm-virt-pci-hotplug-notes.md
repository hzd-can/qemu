# ARM virt PCIe hotplug / QXL 调试记录与待办

## 当前状态

- 当前验证分支：`fix/arm-qxl-rootport-keep-memory`
- 最新提交：`8a5c427d54 pcie: keep ARM display root-port memory decode enabled`
- 状态：WHEA 修复已在 186（ARM64 + Windows 11 22631）上通过多次 reset 验证；
  ARM virt 的 ACPI PCI hot-remove 尚未实现/backport。
- 临时调试项已恢复：Windows `CrashControl\AutoReboot=1`。

## 分支关系

```text
main d17b1e2136
  └─ debug/arm-qxl-rootport-whea              (356916e7，回退根总线 workaround)
       └─ fix/arm-qxl-rootport-keep-memory    (8a5c427d54，本分支)
```

注意：`main` 当前包含 `c0c315e04c` 的 ARM 启动 QXL 直挂根总线 workaround；
`debug/arm-qxl-rootport-whea` 通过 `356916e7` 将该 workaround 回退，恢复 QXL 在
`disp_hotplug` root-port 后面的拓扑。本修复分支继承该拓扑。

## 已确认的问题一：启动期 WHEA

### 根因

Windows 启动早期会短暂清除 `disp_hotplug` root-port 的
`PCI_COMMAND.MEMORY`（Memory Decode）。QEMU 随后删除下游 QXL BAR0 的地址空间
别名和 KVM stage-2 memslot；但 Windows 启动图形路径仍从另一个 vCPU 写 QXL
BAR0，触发：

```text
KVM_EXIT_ARM_NISV (28)
ESR_ISS = 0x46  (write, translation fault level 2, ISV=0)
fault_ipa = 0x14000000 / 0x14166318 (QXL BAR0)
```

QEMU 按硬件语义向 guest 注入外部中止，Windows 报告：

```text
0x124 WHEA_UNCORRECTABLE_ERROR
Parameter1 = 0x11 (Arm Synchronous External Abort)
```

### 修复

给 `PCIESlot` 增加 `x-keep-memory-decode` 属性。在 `pcie-root-port` 配置写中，
一旦 guest 已启用 `PCI_COMMAND_MEMORY`，后续写入若试图清除该位，则将该位补回；
其他命令位仍按 guest 写入生效。仅在 ARM virt 的 `disp_hotplug` root-port 上开启。

该 quirk 避免 Memory Decode 被短暂清零时撤掉 QXL BAR0/KVM 映射。它不是修改
Windows guest 行为，而是 QEMU 侧兼容处理。

## 已确认的问题二：ARM virt 热拔除不响应

### 现象

在 186 Windows 11 ARM guest 上：

- `device_del id=display0` 返回成功，但 `display0` 仍在 QEMU qtree 中；
- `device_del id=net0_device` 返回成功，但 `net0_device` 仍在 QEMU qtree 中；
- guest 中 QXL 和 virtio-net 均保持 `Present=True / Status=OK`；
- QEMU 只置 PCIe attention-button pending，guest 没有写 slot control 执行
  power-off/eject；
- `pnputil /remove-device` 只是移除 guest PnP 对象，不是硬件 eject；重新扫描后会
  重新发现仍存在的 QEMU 设备。

### x86 对照

160（Q35 + Windows 10 x86）上，`device_del id=net0_device` 在约 0.2 秒内完成
unrealize，QEMU trace 显示走的是 ACPI PCI hotplug，而非 PCIe native hotplug：

```text
acpi_pci_unplug_request bsel: 0 slot: 0
acpi_pci_sel_write ...
acpi_pci_eject_slot bsel: 0 slot: 0
acpi_pci_ej_write 0x8 <== 1
```

用户另已验证 Windows 11 x86 也可以正常工作。因此该问题不是 QXL/网卡驱动、
Memory Decode quirk 或 Windows 10/11 版本差异，而是 ARM virt 目前只暴露
PCIe native attention-button 路径，未提供 Windows 熟悉的 ACPI PCI hotplug 路径。

## 上游实现

QEMU v10.1 已经实现 ARM virt ACPI PCI hotplug（2025-07-15 合入，约 18 笔提交，
统计约 626 insertions / 450 deletions，其中相当部分为共享代码重构）。涉及：

- `hw/acpi/pcihp.c`, `include/hw/acpi/pcihp.h`
- `hw/acpi/generic_event_device.c`, `include/hw/acpi/generic_event_device.h`
- `hw/arm/virt.c`, `hw/arm/virt-acpi-build.c`, `include/hw/arm/virt.h`
- `hw/pci-host/gpex-acpi.c`
- `hw/i386/acpi-build.c` 的共享重构

主要能力：

- GED 增加 `AcpiPciHpState`、MMIO hotplug register container、bus link 和事件处理；
- ARM virt 映射 `VIRT_ACPI_PCIHP`；
- ACPI DSDT 增加 slot 描述、`_EJ0`、hotplug OperationRegion 等 AML；
- `acpi-pci-hotplug-with-bridge-support` 开启时，`_OSC` 不再向 OS 授予 native
  PCIe hotplug，Windows 改走 ACPI eject。

上游该属性默认关闭；backport 后需要在 ARM GED 上显式打开。

## 待办事项

- [ ] 从 `main` 新开 `feature/qemu/arm-acpi-pci-hotplug` 分支。
- [ ] 评估并 backport QEMU v10.1 的 ARM ACPI PCI hotplug 提交系列到 8.2 基线。
- [ ] 解决 8.2 与 v10.1 在 GED、`AcpiPciHpState`、ACPI 构建接口上的冲突。
- [ ] 在 ARM virt 的 ACPI GED 上启用 `acpi-pci-hotplug-with-bridge-support`。
- [ ] 先只验证 `device_del id=net0_device`：
  - [ ] QEMU trace 出现 `acpi_pci_unplug_request` 和 `acpi_pci_eject_slot`；
  - [ ] `net0_device` 从 qtree 消失；
  - [ ] guest 网卡 PnP 变为不存在/已移除；
  - [ ] 用原 MAC 和 `netdev=net0` `device_add`，确认恢复 `Status=OK / Up`。
- [ ] 网卡通过后再验证 QXL `display0` 热拔插。
- [ ] 决定 `main` 上 ARM 启动 QXL 的最终拓扑：
  - 保留根总线 workaround；或
  - 采用 root-port 拓扑并合并 `fix/arm-qxl-rootport-keep-memory`。
- [ ] 为 `x-keep-memory-decode` 增加 qtest，覆盖 1/2/4 字节写 `PCI_COMMAND` 的语义。
- [ ] 验证 ACPI PCI hotplug 与 `x-keep-memory-decode` 同时启用时无冲突。
- [ ] 用反复 `system_reset` 回归验证 WHEA 不再出现（`AutoReboot=1` 条件下）。
- [ ] 单独开分支评估 QEMU 8.2 → 10.1 升级；逐笔 rebase 本地 QXL/migration/PCIe
      补丁并评估 VMState/savevm/loadvm 回归成本。
- [ ] 发布前清理调试用 trace/GDB 配置，并确认 186 上运行二进制 hash 与提交一致。

## 验证环境

- 186：ARM64 Kylin host + Windows 11 ARM 22631 guest，QEMU 8.2.9 定制分支。
- 160：x86_64 Kylin host + Windows 10 x86 19045 guest，Q35 + ICH9 ACPI PCI hotplug。
- Windows 11 x86 已由用户验证 hotplug 正常。
