If you're having trouble with Twinkle Tray detecting your displays, try restarting Twinkle Tray and your PC. If that doesn't solve the problem, please review the following documentation.

## Confirming that your monitors are being detected
An important first step is confirming that Twinkle Tray can see your monitor at all. The "Monitor Settings" menu includes a list of all detected displays as of v1.12.0. Twinkle Tray supports communicating with displays over DDC/CI (external monitors) and WMI (internal laptop displays). If neither of these protocols are detected, it will be reflected in this list. If your monitor is not listed here at all, this likely means that Windows cannot see it either. There is probably software presenting/controlling your monitor is a non-standard way (ex. NVIDIA Surround or AMD Eyefinity, wireless connection over Miracast).

![Monitor Settings screenshot](https://raw.githubusercontent.com/xanderfrangos/twinkle-tray/gh-pages/assets/img/faqs-all-displays.jpg)

## Common reasons for monitors not being supported or detected

1. **DDC/CI disabled on monitor** - If your monitor supports DDC/CI, it may need to be turned on. You can typically find this using the On-Screen Display using your monitor's controls. [Example](https://raw.githubusercontent.com/xanderfrangos/twinkle-tray/gh-pages/assets/img/faqs-ddc-ci-menu.jpg)
2. **Out of date drivers** - Check with your device manufacturer's website for the latest graphics drivers. Outdated/corrupted graphics drivers can cause DDC/CI communication to stop functioning. Old AMD drivers have [known DDC/CI isues](https://community.amd.com/thread/244528). Similarly, if you're using a USB or Thunderbolt hub, check if there are updated available for the hub.
3. **Surround/Eyefinity functionality** - NVIDIA Surround and AMD Eyefinity are not compatible with DDC/CI. This software combines monitors into one virtual display, stripping away the ability for Windows to communicate directly with the displays.
4. **Not being physically connected** - Connecting to your display wirelessly (ex. Miracast) is not supported by Twinkle Tray. Wired HDMI, DisplayPort, and DVI connections are supported.
5. **No DDC/CI support** - Finally, your monitor may not support DDC/CI. Please refer to the user manual and specifications for if it's supported. For example, most consumer televisions do not support DDC/CI.

If you're still having issues, I recommend trying Twinkle Tray on another PC or checking if other software can detect the displays (ex. Monitorian).