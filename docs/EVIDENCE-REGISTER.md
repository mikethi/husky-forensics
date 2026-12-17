# Evidence Register

This register records known source locations and findings. Local paths are
included as provenance hints; they are not links available to repository
readers unless the corresponding sanitized artifacts are separately added.

## GXP/RIO kernel-module analysis

Report directory:

`~/husky-forensics-reports/edgetpu-ext-interface-20261217T161147Z`

Reported files:

- `REPORT-INFO.txt`
- `SOURCE-MODULES.sha256`
- `rio-edgetpu-ext-driver-cmd.txt`
- `rio-interface-symbols.txt`
- `gxp-iif-init.txt`
- `gxp-mcu-after-map.txt`
- `gxp-ioctl-call-1.txt`
- `gxp-ioctl-call-2.txt`
- `gxp-ioctl-call-3.txt`
- `gxp-unmap-mailbox.txt`
- `interface-relocations.txt`
- `OUTPUTS.sha256`

Source bundle:

`~/husky-evidence-preserved/husky-keymint-driver-analysis-20261217T154804Z`

Archive SHA256:

`124aab853809f6da344663774d5659432b63ed7337c80a78ae421b4f6a327122`

Module SHA256 values:

| Module | SHA256 |
|---|---|
| rio.ko | `ef50659fc026a157bf97bd52a645dcd1eabe2adbada30c200af7bf00d65f3fab` |
| gxp.ko | `fbffab8a96caa59acaef57e36762ef0feb500b9f1bf7446f7616c6128ef65004` |
| mailbox-wc.ko | `2b062534ebb8d8562ede2e75137709c42751acfd08883a5ff5bc33823d51c034` |
| acpm_mbox_test.ko | `3dd345010a68d005f31e2b5753821a424c22d0610ae4a4852598c4d074eac60b` |

All four modules were identified as AArch64 ELF64 relocatable modules.
Their reported vermagic is:

`6.1.145-android14-11-g164ae0b804dd-ab14810637 SMP preempt mod_unload modversions aarch64`

## Device tree

Source:

`~/husky-evidence-preserved/husky-keymint-driver-analysis-20261217T154804Z/evidence/driver-analysis/vendor-kernel.dts`

SHA256:

`1f1b47bf9565ecf61ca7a31b4e9adef470cf66a147f51d9211dc64722b00fbfe`

Reported nodes include:

- AoC mailbox controllers at `0x15200000`, `0x15220000`, and `0x15240000`.
- AoC at `0x17000000`.
- RIO at `0x1A000000`, compatible `google,edgetpu-zuma`.
- GXP at `0x20C00000`, compatible `google,gxp-zuma`.
- GXP `tpu-device` reference to the RIO node.

## ConfigInfrastructure

AOSP source path:

`~/aosp-husky/aosp/packages/modules/ConfigInfrastructure`

APEX version: `361153320`

`aconfig_flags.pb` SHA256:

`22445679a2086b816e5c80b88a0a035b6b8dee8a9620baec52a6382ac0163ff1`

Relevant source finding:

`UnattendedRebootManager.tryRebootOrSchedule()` calls
`rebootAndApply(... slotSwitch=false)`.

Associated AOSP commit:

`3bc6f40e4d76f7a7816629460ce50af0cafdddd2`

## Citadel / KeyMint

Reported source findings:

- `vendor.citadeld` is initially disabled.
- Init enables it on `vendor.all.modules.ready=1`.
- Executable: `/vendor/bin/hw/citadeld`.
- AuthSecret uses `nos::CitadeldProxyClient::Open()`.

## Omamobile

Relevant plans and tests include:

- `device/husky/UFS-PLAN.md`
- `core/tests/manifest_rules.rs`
- `core/tests/write_path.rs`
- `packages/omamobile-omarchy/test/reboot-coordinator-policy.sh`
- `packages/omamobile-boot-update/test/hsm-ap-coordination.sh`

The last two test paths and their current repository state must be verified
before claiming they are present in a published source tree.
