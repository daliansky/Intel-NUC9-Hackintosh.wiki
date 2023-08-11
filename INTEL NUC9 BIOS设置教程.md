## INTEL NUC9 BIOS设置教程

- 进入 `BIOS` 设置选项

  开机，在出现LOGO标志后，按 `F10` 进入 `BIOS`

![NUC9_BIOS_SETUP_00001](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00001.png)

- 默认的 `BIOS` 界面如图所示

  左上角的 `QXCFL579` 是 `BIOS` 的版本，如果你的机器使用有问题的话，建议更新到该版本；

![NUC9_BIOS_SETUP_00002](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00002.png)

- 点击 `Advanced` ，进入设置选项，点击 `STORAGE`

![NUC9_BIOS_SETUP_00003](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00003.png)

- 如果你的机器里没有安装 `SATA SSD` 的话，建议禁用 `SATA Controller(s)`

![NUC9_BIOS_SETUP_00004](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00004.png)

- `Onboard Devices` 中禁用 `HDMI CEC Control`
  - [ ] `HDMI CEC Control`

![NUC9_BIOS_SETUP_00005](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00005.png)

- `USB` 设置选项使用默认值

![NUC9_BIOS_SETUP_00006](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00006.png)

- `Video` 设置选项使用默认值

![NUC9_BIOS_SETUP_00007](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00007.png)

- `Security` 设置选项中需要禁用 `Intel Platform Trust Technology` 以及 `Intel Software Guard Extensions(SGX)`
  - [ ] `Intel Platform Trust Technology` 
  - [ ] `Intel Software Guard Extensions(SGX)`
  - [ ] `Thunderbolt Security Level` - `Legacy Mode`

![NUC9_BIOS_SETUP_00008](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00008.png)

- `Boot` 设置选项，禁用以下选项
  - [ ] `Fast Boot`
  - [ ] `Boot USB Devices First`
  - [ ] `Boot Network Devices Last`

![NUC9_BIOS_SETUP_00009](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00009.png)

禁用 `Network Boot`

- [ ] `Ethernet1 Boot`
- [ ] `Ethernet2 Boot`

![NUC9_BIOS_SETUP_00010](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00010.png)

其它选项按个人喜好调整

![NUC9_BIOS_SETUP_00011](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00011.png)

确认无误后，按 `F10` 保存退出重启即可生效

![NUC9_BIOS_SETUP_00012](https://raw.githubusercontent.com/daliansky/Intel-NUC9-Hackintosh/main/Docs/images/BIOS/NUC9_BIOS_SETUP_00012.png)

## Intel NUC9 驱动及BIOS下载

请[点击前往]([Support for Intel® NUC 9 Extreme Kit - NUC9i9QNX](https://www.intel.com/content/www/us/en/support/products/190107/intel-nuc/intel-nuc-kits/intel-nuc-kit-with-9th-generation-intel-core-processors/intel-nuc-9-extreme-kit-nuc9i9qnx.html))