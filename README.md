# Orange Pi 5 Plus (WKS55FHD001) OpenHarmony 6.1 LTS Manifest

Repo manifest for building OpenHarmony 6.1 LTS (`OpenHarmony-6.1.0.35`, Linux `6.6.101`) on Orange Pi 5 Plus (RK3588) with the 5.5-inch WKS55FHD001 MIPI DSI screen, Goodix GT911 touchscreen, and an M.2 E-Key RTL8852BE Wi-Fi 6 / USB Bluetooth module.

- Unmodified OpenHarmony 6.1 LTS projects stay pinned to official upstream repositories (`ohos.xml`) and verified `ohos-porting-communities` overlay commits (`opi5p-wks55.xml`).
- Modified repositories are hosted under `github.com/cdryzun/opi5p-ohos61-*` and pinned to exact commit SHAs in `opi5p-wks55.xml`.

## Modified Repositories

| Local Path | Repository | Summary |
| :--- | :--- | :--- |
| `device/board/opc` | `opi5p-ohos61-device_board_opc` | WKS55FHD001 DTS, dual 2.5G RTL8125B tuning (`rtl8125b-2.fw`, `regulatory.db`, `PCIEASPM_PERFORMANCE`, `1024` rings, `BBR/FQ`, `opi5p_net_tune` A76 IRQ/RPS/EEE-off), `rkcif`/`rkisp` NULL-deref & `access_tokenid` TTY spam patches, RTL8852BE `HCI_CHANNEL_USER` BT HAL, Camera VDI & `NV21`/`NV12` `v4l2_utils.h` |
| `device/soc/opc` | `opi5p-ohos61-device_soc_opc` | Mali-G610 Vulkan ICD (`/vendor/etc/vulkan/icd.d/mali_icd.json`) and board camera/ISP hooks |
| `vendor/opc` | `opi5p-ohos61-vendor_opc` | Official vertical-scan landscape params (`scan_type=1`, `rotate_policy=1`, `phyrotation.offset=0`), `DPI=180`, Camera `BACK` + `NORMAL`/`CAPTURE`/`VIDEO` HCS profiles, `Codec/Exif/Scale/Face` pipeline config |
| `foundation/window/window_manager` | `opi5p-ohos61-window_window_manager` | Sensor rotation alignment for landscape default orientation |
| `applications/standard/launcher` | `opi5p-ohos61-applications_launcher` | Landscape default layout config |
| `build` | `opi5p-ohos61-build` | Prebuilts CDN user-agent header, `--legacy-peer-deps`, Node 18 symlink |
| `arkcompiler/runtime_core` | `opi5p-ohos61-arkcompiler_runtime_core` | Ensure local `tsc` symlink exists in `compile_declgen.sh` |

Note: The required 2-line upstream Wi-Fi scan `SIGSEGV` fix in `foundation/communication/wifi` (`wifi_hdi_util.c`, `HdiBssGetVendorBeacon` -> `HdiBssGetVendorIe(scanResult->beaconIe, ...)`) is distributed in `opi5p-ohos61-patches-v6.1lts-r1.tar.gz` and must be applied before building so Wi-Fi scanning does not crash `wifi_manager_service`.

## Sync and Build

```bash
(
  set -euo pipefail

  # SSH (requires a registered GitHub SSH key):
  repo init -u git@github.com:cdryzun/opi5p-ohos61-manifest.git -b refs/tags/v6.1lts-wks55-r1 -m default.xml
  # Anonymous HTTPS alternative:
  # repo init -u https://github.com/cdryzun/opi5p-ohos61-manifest.git -b refs/tags/v6.1lts-wks55-r1 -m default.xml

  repo sync -c -j4
  repo forall -c "git lfs pull"

  # Apply required 2-line Wi-Fi scan crash fix from the v6.1lts-wks55-r1 release patch bundle:
  PATCH_DIR=$(mktemp -d)
  trap 'rm -rf "$PATCH_DIR"' EXIT
  tar -xzf /path/to/opi5p-ohos61-patches-v6.1lts-r1.tar.gz -C "$PATCH_DIR"
  WIFI_REPO=foundation/communication/wifi
  WIFI_PATCH="$PATCH_DIR/foundation_communication_wifi.patch"
  if git -C "$WIFI_REPO" apply --check "$WIFI_PATCH" 2>/dev/null; then
    git -C "$WIFI_REPO" apply "$WIFI_PATCH"
  elif ! git -C "$WIFI_REPO" apply --reverse --check "$WIFI_PATCH" 2>/dev/null; then
    exit 1
  fi

  bash build/prebuilts_download.sh
  ./build.sh --product-name opi5plus --no-prebuilt-sdk --ccache --deps-guard=false
)
```

Note on `--deps-guard=false`: Upstream `third_party/cangjie_runtime:libcangjie-demangle.so` fails OHOS 6.1 `deps_guard` when `vendor/opc/opi5plus/config.json` inherits `cangjie.json`. Passing `--deps-guard=false` completes the image build cleanly with exit code `0`.

## Prebuilt Firmware

Prebuilt clean-flash `update.img` (`7z` compressed to `724 MiB`, unpacks to `3.8 GiB` / `4,086,315,594` bytes), `SHA256SUMS.txt`, and `opi5p-ohos61-patches-v6.1lts-r1.tar.gz` are published at [cdryzun/opi5plus-openharmony-wks55](https://github.com/cdryzun/opi5plus-openharmony-wks55/releases).
