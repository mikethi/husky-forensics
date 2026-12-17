# Husky Forensics — Consolidated Summary

## Target platform

The investigation target is the physical Google Pixel 8 Pro (Husky),
Tensor G3 / Zuma / GS301 platform. Findings should not be generalized to
Pixel 9 or other Zuma-family devices without separate evidence.

## GXP and RIO

Static kernel-module analysis supports a GXP-to-RIO relationship through
module dependencies, relocations to RIO's exported
`edgetpu_ext_driver_cmd` symbol, and the GXP device-tree `tpu-device`
reference to the RIO node.

The RIO command entry uses selectors 0–3; selectors above 3 are rejected
with `-ENOENT`. Caller analysis associates the selectors with DMA mapping,
DMA unmapping, mailbox queue linking, and IIF initialization paths.

These are static call-graph findings. They do not establish that any
particular path executed on the physical device.

No direct HSM or KeyMint relationship has been established by this
GXP/RIO kernel-module analysis.

## Device tree

The examined Husky device tree contains AoC mailbox controllers, an AoC
node, a RIO EdgeTPU node, and a GXP node. The GXP node references RIO
through `tpu-device`; AoC, RIO, and GXP reference a shared GSA phandle.

These declarations establish configured hardware relationships in the
examined device tree, not runtime mailbox traffic or firmware behavior.

## ConfigInfrastructure and reboot coordination

The examined ConfigInfrastructure APEX contains flags relating to
unattended reboot, SIM-PIN replay, charger dependencies, reboot
notifications, and custom reboot timing.

`UnattendedRebootManager.tryRebootOrSchedule()` calls
`rebootAndApply(... slotSwitch=false)`. This establishes that this
specific AOSP call does not request a slot switch. It does not prove that
no other component or firmware path can perform slot-related operations.

## UFS and Omamobile

The UFS investigation distinguishes the two boot LUNs from the other
enumerated UFS devices and partitions. The examined Omamobile write
configuration targets selected Android boot-image partitions and userdata.
It excludes PBL, LDFW, bootloader partitions, slot A, persist, EFS, modem,
and vbmeta.

The documented UFS hibern8 state is distinct from full system suspend.

## Citadel and KeyMint

The examined init configuration initially disables `vendor.citadeld`
and enables it when `vendor.all.modules.ready=1`. The executable is
`/vendor/bin/hw/citadeld`. AuthSecret uses
`nos::CitadeldProxyClient::Open()`.

No direct evidence in the currently consolidated findings establishes
a GXP/RIO-to-KeyMint call path or a separate "vendor calls = 1" marker.

## Evidence discipline

All findings must retain their evidence class:

- CONFIRMED: directly supported by an examined artifact or reproducible test.
- PARTIAL: some relevant evidence exists, but the full claim is not proven.
- DOCUMENTED_ONLY: recorded in notes or plans, without the underlying
  artifact reproduced in this publication.
- UNVERIFIED: requires additional examination or runtime confirmation.

Do not promote static evidence into runtime claims.
