If you're having trouble with Twinkle Tray detecting your displays, try restarting Twinkle Tray and your PC. If that doesn't solve the problem, please review the following documentation.

## Confirm that your monitors are being detected
 The "Monitor Settings" menu includes a list of all detected displays. Twinkle Tray supports communicating with displays over DDC/CI (external monitors) and WMI (internal laptop displays). If neither of these protocols are detected, it will be reflected in this list. If your monitor is not listed here at all, this likely means that Windows cannot see it either.

![Monitor Settings screenshot](https://raw.githubusercontent.com/xanderfrangos/twinkle-tray/gh-pages/assets/img/faqs-all-displays.jpg)

## Common reasons for monitors not being supported or detected

1. **DDC/CI disabled on monitor** - If your monitor supports DDC/CI, it may need to be turned on. You can typically find this using the On-Screen Display using your monitor's controls. [Example](https://raw.githubusercontent.com/xanderfrangos/twinkle-tray/gh-pages/assets/img/faqs-ddc-ci-menu.jpg)
2. **Graphics drivers issues** - Check with your device manufacturer's website for the latest graphics drivers. Outdated/corrupted graphics drivers can cause DDC/CI communication to stop functioning. Old AMD drivers have [known DDC/CI isues](https://community.amd.com/thread/244528). Similarly, if you're using a USB or Thunderbolt hub, check if there are updates available for the hub.
3. **Cable or port issues** - Some users have reported that changing cables/ports have fixed compatibility issues. For example, switching from HDMI to DisplayPort.
4. **Surround/Eyefinity functionality** - NVIDIA Surround and AMD Eyefinity are not compatible with DDC/CI. This software combines monitors into one virtual display, stripping away the ability for Windows to communicate directly with the displays.
5. **Not being physically connected** - Connecting to your display wirelessly (ex. Miracast) is not supported by Twinkle Tray. Wired HDMI, DisplayPort, and DVI connections are supported.
6. **Incompatable hardware** - Some hub and converters may strip DDC/CI functionality. If possible, test these monitors without the hubs and/or converters to see if they're causing the issue.
7. **No DDC/CI support** - Finally, your monitor may not support DDC/CI. Please refer to the user manual and specifications for if it's supported. For example, most consumer televisions do not support DDC/CI.

_If you're still having issues, check if other software (ex. ClickMonitorDDC, Monitorian) can change the brightness on your displays. Please let me know if it works with other software but not Twinkle Tray in the [Monitor Compatibility Issues discussions](https://github.com/xanderfrangos/twinkle-tray/discussions/categories/monitor-compatibility-issues)._