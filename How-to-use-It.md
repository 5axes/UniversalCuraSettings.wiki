
Select the type of settings you want to apply to your current Cura configuration

![Selection](https://github.com/5axes/UniversalCuraSettings/blob/main/images/settings.jpg)


- Extruder type   : Bowden or Direct drive
- The Nozzle Size : 0.2 0.4 0.6 0.8 1.0
- The Material    : PLA, ABS, PETG, TPU

- The type of Intent  :

1. [standard](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-standard)
1. [bed adhesion](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-bed-adhesion)
1. [warping](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-warping)
1. [top surface](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-top-surface)
1. [extra quality](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-extra-quality)
1. [mechanical](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-mechanical)
1. [small part](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-small-part)
1. [figurine](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-figurine)
1. [prototype](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-prototype)
1. [support](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-support)
1. [vase](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-vase)
1. [save material](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-save-material)

Press the Button **APPLY** to modify your current configuration according to your choice. A message will be display at the end of the modification with the number of modified parameters.

![Number of modified parameters](https://github.com/5axes/UniversalCuraSettings/blob/main/images/number-of-modification.jpg)

A List of modified parameters are describe in the Log File of Cura.

### Standard Settings Option

![Standard Settings](https://github.com/5axes/UniversalCuraSettings/blob/main/images/standard_settings.png)

This option are used to modify a large number of settings which are call ["Standard settings"](https://github.com/5axes/UniversalCuraSettings/wiki/Mode-standard#general-settings).

The first time you used the plugin up to 70 parameters are modified this is mainly this standard settings. Then depending of the intent you decide to use less than 20 parameters are generaly modified. By uncheking this option the initial bunch of parameters are not modified.

### Help informations

The question is often asked : "which settings are changed by the plugin". For more info, you can click on the help icons, located next to the settings to access the Wiki pages of the different settings.

![Help](https://github.com/5axes/UniversalCuraSettings/blob/main/images/help.png)

In the Cura log file you will also find for each action, the list of variables and values modified by the plugin : 

![log info](https://github.com/5axes/UniversalCuraSettings/blob/main/images/log_info.png)

As well as a message showed by the plugin concerning the number of parameters modified :
 
![Message](https://github.com/5axes/UniversalCuraSettings/blob/main/images/info_modi.png)


## Limit the number of modified parameter

If you don't want the Plugin to modify some parameters related to the material or the diameter of the nozzle, you can leave these parameters unspecified.

- Extruder Type : unknown
- Nozzle size  : not specified
- Material : unknown

![Limited modification](https://github.com/5axes/UniversalCuraSettings/blob/main/images/limited_modification.png)

## Use two modes successively

If you want to use two different types of settings (e.g. one setting for a mechanical part and then set the parameters to limit warping problems); you can first apply the mode: **mechanical** Press Apply , then change to **warping** mode and press Apply again.


![Mechanical](https://github.com/5axes/UniversalCuraSettings/blob/main/images/mechanical.png)
+
![Warping](https://github.com/5axes/UniversalCuraSettings/blob/main/images/warping.png)


![Messages modifications](https://github.com/5axes/UniversalCuraSettings/blob/main/images/messages.png)