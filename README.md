<div align="center">

<img src="mono-blahaj.gif" alt="Mono" width="100%" />

[![followers](https://img.shields.io/github/followers/monoyuh?label=follow&style=for-the-badge&logo=github&color=181717)](https://github.com/monoyuh)
[![views](https://komarev.com/ghpvc/?username=monoyuh&label=views&color=5BCEFA&style=for-the-badge)](https://github.com/monoyuh)
[![repos](https://img.shields.io/badge/repos-104-2ea44f?style=for-the-badge&logo=github)](https://github.com/monoyuh?tab=repositories)

<img src="gradient-bar.svg" alt="" width="100%" height="14" />

**estonia 🇪🇪**

</div>

<br>

building [**OnomiumROM**](https://github.com/monoyuh/OnomiumROM) for the redmi note 8t. the rest is kernels, a firefox fork, and a baby linux distro.

### projects

| | |
|---|---|
| [**OnomiumROM**](https://github.com/monoyuh/OnomiumROM) | android 11 rom, no gapps, 4gb-ram tuned |
| [**OnomiumNEXT**](https://github.com/monoyuh/OnomiumNEXT) | custom sm6125 kernel · clang lto |
| [**android_device_xiaomi_ginkgo**](https://github.com/monoyuh/android_device_xiaomi_ginkgo) | the device tree |
| [**onomium-docker**](https://github.com/monoyuh/onomium-docker) | reproducible build env |
| [**onomium-bootanimation**](https://github.com/monoyuh/onomium-bootanimation) | stored-png boot animation |
| [**duskfox**](https://github.com/monoyuh/duskfox) | speed-tuned firefox esr fork |
| [**monara-linux**](https://github.com/monoyuh/monara-linux) | minimal linux distro |

<details>
<summary><b>the whole OnomiumROM ecosystem (42 repos)</b></summary>

**core** — `OnomiumROM` · `onomium-manifest` · `onomium-ci` · `onomium-docs` · `onomium-wiki` · `onomium-build-scripts` · `onomium-patches` · `onomium-docker` · `onomium-blob-extractor` · `onomium-flash-tools` · `onomium-releaser` · `onomium-benchmarks` · `onomium-ota`
**device & vendor** — `android_device_xiaomi_ginkgo` · `android_device_xiaomi_sm6125-common` · `android_device_xiaomi_willow` · `android_device_xiaomi_trinket-common` · `android_vendor_xiaomi` · `android_vendor_xiaomi_willow` · `android_vendor_xiaomi_firmware` · `onomium-sepolicy-ginkgo` · `onomium-sepolicy-sm6125`
**kernel** — `OnomiumNEXT` · `OnomiumNEXT-anykernel` · `android_kernel_xiaomi_sm6125-modules` · `android_kernel_xiaomi_sm6125-devicetrees`
**product** — `onomium-vendor` · `onomium-profiles` · `onomium-overlay` · `android_packages_apps_OnomiumSettings` · `android_packages_apps_OnomiumUpdater`
**assets** — `onomium-bootanimation` · `onomium-dtbo` · `onomium-branding` · `onomium-wallpapers` · `onomium-fonts` · `onomium-recovery` · `onomium-changelog` · `onomium-website`

62 reference forks indexed in [`FORKS.md`](https://github.com/monoyuh/OnomiumROM/blob/main/FORKS.md).

</details>

### roadmap

- [x] device tree + vendor for ginkgo
- [x] OnomiumNEXT kernel boots
- [x] split into a multi-repo ecosystem
- [x] docs + patches
- [ ] first full rom build boots
- [ ] flash + daily-driver test
- [ ] v1 release
- [ ] 73hz dtbo polish

### devices

| device | codename | state |
|---|---|---|
| redmi note 8 / 8t | ginkgo | main target |
| redmi note 8 variants | willow | planned |
| sm6125 platform | trinket-common | shared base |

### stack

<div align="center">

<img src="https://skillicons.dev/icons?i=c,kotlin,java,rust,linux,bash,git&theme=dark" alt="stack" />

</div>

<details>
<summary><b>how to flash</b></summary>

```bash
adb reboot bootloader
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img   # 73hz build only — 74/75 breaks touch
fastboot reboot
```

back up `boot` and `dtbo` first.

</details>

### activity

<div align="center">

[![commits/yr](https://img.shields.io/github/commit-activity/y/monoyuh/OnomiumROM?style=for-the-badge&label=commits%2Fyr&color=5BCEFA)](https://github.com/monoyuh/OnomiumROM)
[![last commit](https://img.shields.io/github/last-commit/monoyuh/OnomiumROM?style=for-the-badge&label=last%20commit&color=0e75b6)](https://github.com/monoyuh/OnomiumROM)
[![release](https://img.shields.io/github/v/release/monoyuh/OnomiumROM?style=for-the-badge&label=release&color=5BCEFA)](https://github.com/monoyuh/OnomiumROM/releases)

</div>

### stats

<div align="center">

![profile](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=monoyuh&theme=tokyonight)

<table>
  <tr>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=monoyuh&theme=tokyonight" alt="stats" /></td>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=monoyuh&theme=tokyonight" alt="langs" /></td>
  </tr>
  <tr>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=monoyuh&theme=tokyonight" alt="commits" /></td>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=monoyuh&theme=tokyonight&utcOffset=2" alt="time" /></td>
  </tr>
</table>

![streak](https://streak-stats.demolab.com/?user=monoyuh&theme=tokyonight&hide_border=true)

![contributions](https://ghchart.rshah.org/5BCEFA/monoyuh)

</div>

<img src="https://capsule-render.vercel.app/api?type=shark&color=0:0b5c7a,100:5BCEFA&height=60&section=footer" alt="" />

<div align="center"><sub>breaking things since forever</sub></div>
