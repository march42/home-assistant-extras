# Overview

[Paulmann](https://en.paulmann.com/) [(german)](https://paulmann.de)
is specialized in manufacturing luminaires and lamps.

The [Zigbee 3.0] Smart Home products are Zigbee certified
and (most likely) compatible to other Zigbee certified products.

# Known Issues

## Zigbee modelID

The products use a range of embedded controllers.
Those controllers are Zigbee certified and provide the functionality.
The certified controller chips are used in various products
which saves development resource and provides great products at reasonable price.
Some of the products sold are in fact controller bundled with luminaire.

**The Zigbee modelID depends on the used controller chip and firmware.**

For Zigbee the products are mostly indistinguishable
just by modelID and manufacturer name.

The controllers capabilities should best be read from itself.

## red bug

Some of the older RGB controller won't display red color `rgb: [255,0,0]`
when parameters are `{x:0.701, y:0.299}` exactly.
The controller will not change color.

To fix this the color coordinates need minimal adjustment e.g. `{x:0.7006, y:0.2993}`.
Zigbee2MQTT will apply this fix, if light is exposed with parameter `applyRedFix: true`.

# Devices

| Adjustment | Description |
| --- | --- |
| applyRedFix | needs color red {x:0.701,y:0.299} to be adjusted to display |
| onLevelSupported | supports configuration of startup level |

## Device ID

Cluster 0x0000 Basic attribute 0x0008 GenericDevice-Class
Cluster 0x0000 Basic attribute 0x0009 GenericDevice-Type

| Device ID | Description | notes |
| --- | --- | --- |
| 0x0100 | On/Off Light |  |
| 0x0101 | Dimmable Light | minimum light level SHALL be 0x01 and the maximum light level SHALL be 0xfe |
| 0x0102 | Color Dimmable Light | 0x01 <= light level <= 0xfe, ColorCapabilities at least XY |
| 0x0108 | On/Off Ballast |  |
| 0x0109 | Dimmable Ballast |  |
| 0x010a | On/Off Plug-In Unit |  |
| 0x010b | Dimmable Plug-In Unit |  |
| 0x010c | Color Temperature Light |  |
| 0x010d | Extended Color Light |  |

## Cluster

| Cluster | Direction | Description |
| --- | --- | --- |
| 0x0000 | Server | Basic |
| 0x0003 | Server | Identify |
| 0x0004 | Server | Groups |
| 0x0005 | Server | Scenes |
| 0x0006 | Server | On/Off |
| 0x0008 | Server | Level Control for Lighting |
| 0x0300 | Server | Color Control |
| 0x1000 | Server | Touchlink Commissioning |
| 0x0406 | Client | Occupancy Sensing |
| 0x0019 | Client | OTA Upgrade |

### Cluster Attributes

| Cluster | Attribute | Description |
| --- | --- | --- |
|  | ClusterRevision | revision of cluster definition according to Zigbee Cluster Library |
| --- | --- | --- |
| On/Off | OnOff | current On/Off state |
| On/Off | OnTime |  |
| On/Off | OffWaitTime | current On/Off state |
| On/Off | StartUpOnOff | current On/Off state |
| --- | --- | --- |
| Level | CurrentLevel | current brightness level |
| Level | RemainingTime |  |
| Level | Options |  |
| Level | StartUpCurrentLevel | brightness level on startup |
| --- | --- | --- |
| Color Control | CurrentHue |  |
| Color Control | CurrentSaturation |  |
| Color Control | RemainingTime |  |
| Color Control | CurrentX |  |
| Color Control | CurrentY |  |
| Color Control | ColorMode |  |
| Color Control | Options |  |
| Color Control | EnhancedCurrentHue |  |
| Color Control | EnhancedColorMode | 0x00 CurrentHue and CurrentSaturation, 0x01 CurrentX and CurrentY, 0x02 ColorTemperatureMireds, 0x03 EnhancedCurrentHue and CurrentSaturation |
| Color Control | ColorLoopActive |  |
| Color Control | ColorLoopDirection |  |
| Color Control | ColorLoopTime |  |
| Color Control | ColorCapabilities | 0x0001=HS, 0x0002=enhanced Hue, 0x0004=ColorLoop, 0x0008=XY, 0x0010=ColorTemperature |
| Color Control | ColorTemperatureMireds | color temperature in mireds (==1,000,000/Kelvin) |
| Color Control | ColorTempPhysicalMinMireds | physical limit minimum mired |
| Color Control | ColorTempPhysicalMaxMireds | physical limit maximum mired |
| Color Control | StartUpColorTemperatureMireds | color temperature on startup |
| --- | --- | --- |
| Ballast Configuration | PhysicalMinLevel | 0x01 – 0xfe |
| Ballast Configuration | PhysicalMaxLevel | 0x01 – 0xfe |
| Ballast Configuration | BallastStatus | 0x01=ballast not fully operational, 0x02=lamps faulty |
| Ballast Configuration | MinLevel | 0x01 – 0xfe |
| Ballast Configuration | MaxLevel | 0x01 – 0xfe |
| Ballast Configuration | PowerOnLevel | 0x01 – 0xfe |
| Ballast Configuration | PowerOnFadeTime | 0x0000 – 0xfffe |
| Ballast Configuration | IntrinsicBallastFactor | 0x00 – 0xfe |
| Ballast Configuration | BallastFactorAdjustment | 0x64 – MS, Actual light output = configured light output x BallastFactorAdjustment / 100% |
| Ballast Configuration | LampQuantity | number of lamps connected to this ballast |
| Ballast Configuration | LampType |  |
| Ballast Configuration | LampManufacturer |  |
| Ballast Configuration | LampRatedHours |  |
| Ballast Configuration | LampBurnHours |  |
| Ballast Configuration | LampAlarmMode |  |
| Ballast Configuration | LampBurnHoursTripPoint |  |
| --- | --- | --- |
| Basic | ZCLVersion |  |
| Basic | ApplicationVersion |  |
| Basic | StackVersion |  |
| Basic | HWVersion |  |
| Basic | ManufacturerName |  |
| Basic | ModelIdentifier |  |
| Basic | DateCode |  |
| Basic | PowerSource |  |
| Basic | GenericDeviceClass | 0x00=lighting |
| Basic | GenericDeviceType | 0xFF=unspecified |
| Basic | ProductCode |  |
| Basic | ProductURL |  |
| Basic | ManufacturerVersionDetails |  |
| Basic | SerialNumber |  |
| Basic | ProductLabel |  |
| Basic | SWBuildID |  |
| --- | --- | --- |
| Identify | IdentifyTime |  |
| --- | --- | --- |
| Groups | NameSupport |  |
| --- | --- | --- |
| Scenes | NameSupport |  |

## Dimmable Light

### 500.52

Soret LED Birne SmartHome ZigBee 8,5W = 51W E27 warm dimmbar

## RGB Light

### 500.49

Smart Home Zigbee Schalt/Dimm Controller bis 60W 12V DC

## RGBW Light

### 500.47

Smart Home Zigbee Maxled RGBW Controller max. 144W 24V

### model 500.54

{"id":28,"type":"Router","ieeeAddr":"0x00158d0003031233","nwkAddr":34165,"manufId":4509,"manufName":"Paulmann Licht GmbH ","powerSource":"Mains (single phase)","modelId":"RGBW light ","epList":[1],"endpoints":{"1":{"profId":260,"epId":1,"devId":269,"inClusterList":[0,4,3,6,8,5,768,4096],"outClusterList":[25],"clusters":{"lightingColorCtrl":{"attributes":{"colorCapabilities":31,"colorTempPhysicalMin":153,"colorTempPhysicalMax":370,"colorMode":1,"currentX":22937,"currentY":9699,"colorTemperature":0}},"genOnOff":{"attributes":{"onOff":1}},"genLevelCtrl":{"attributes":{"currentLevel":254}},"genBasic":{"attributes":{"modelId":"RGBW light ","manufacturerName":"Paulmann Licht GmbH ","powerSource":1,"zclVersion":2,"appVersion":6,"stackVersion":1,"hwVersion":1,"dateCode":"Jan 24 2019","swBuildId":"1218-0909","genericDeviceType":255,"genericDeviceClass":0,"productCode":{"type":"Buffer","data":[0,0,1,2]}}}},"binds":[],"configuredReportings":[],"meta":{"onLevelSupported":false,"scenes":{"10_452":{"name":"Scene 10","state":{"state":"ON","color_mode":"xy","color":{"x":0.36553895591924646,"y":0.1255655934481749,"hue":290,"saturation":100,"h":290,"s":100},"brightness":3,"color_temp":153}},"11_452":{"name":"green","state":{"state":"ON","color_mode":"xy","color":{"x":0.40529977687917507,"y":0.5884109587175634,"hue":80,"saturation":100,"h":80,"s":100},"brightness":3,"color_temp":228}}}}}},"appVersion":6,"stackVersion":1,"hwVersion":1,"dateCode":"Jan 24 2019","swBuildId":"1218-0909","zclVersion":2,"interviewCompleted":true,"interviewState":"SUCCESSFUL","meta":{"configured":"0.0.0"},"lastSeen":1796219625927}

RGBW+ tuneable white range 153-370

[11/25/2026, 1:34:49 PM] zhc:tz: Read result of 'genBasic': {"appVersion":6,"dateCode":"Jan 24 2019","hwVersion":1,"manufacturerName":"Paulmann Licht GmbH "}
[11/25/2026, 1:36:56 PM] zhc:tz: Read result of 'genBasic': {"dateCode":"Jan 24 2019","hwVersion":1,"manufacturerName":"Paulmann Licht GmbH ","modelId":"RGBW light "}
[11/25/2026, 1:37:37 PM] zhc:tz: Read result of 'genBasic': {"productCode":{"type":"Buffer","data":[0,0,1,2]}}
[11/25/2026, 1:38:05 PM] zhc:tz: Read result of 'genBasic': {"productCode":{"type":"Buffer","data":[0,0,1,2]},"productUrl":" "}
[11/25/2026, 1:38:38 PM] zhc:tz: Read result of 'genBasic': {"stackVersion":1,"swBuildId":"1218-0909","zclVersion":2}

- no startup ... modes attribute


## CCT Light

- 50391 E27 4.7W 470lm frosted
- 50392 - 00.00.01 20200710 - E27 7W 806lm frosted
- 50393 - 00.00.01 20190916 - E27 4.7W 470lm clear
- 50394 E27 7W 806lm clear
- 50395 - 00.00.01 20200710 - E27 7W Edison 806lm clear
- 50396 E27 7W 95mm Globe 806lm frosted

### 500.46

MaxLED Zigbee controller Tunable White bis 144 W 24 V

[4.12.2026, 18:10:18] zhc:tz: Read result of 'genBasic': {"dateCode":"20190515","hwVersion":1,"manufacturerName":"Paulmann Licht","modelId":"500.46","swBuildId":"1400-0001"}

### 503.95

{"id":29,"type":"Router","ieeeAddr":"0x00158d00050840c1","nwkAddr":120,"manufId":4137,"manufName":"Paulmann lamp","powerSource":"Mains (single phase)","modelId":"CCT Light","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":268,"inClusterList":[0,4,3,6,8,5,768,65535,65535,4096,4111],"outClusterList":[25,4111],"clusters":{"genBasic":{"attributes":{"modelId":"CCT Light","manufacturerName":"Paulmann lamp","powerSource":1,"zclVersion":2,"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":16,"colorTempPhysicalMin":153,"colorTempPhysicalMax":454,"colorTemperature":370}},"genOnOff":{"attributes":{"onOff":1}}},"binds":[],"configuredReportings":[],"meta":{}},"242":{"profId":41440,"epId":242,"devId":102,"inClusterList":[33],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01","zclVersion":2,"interviewCompleted":true,"interviewState":"SUCCESSFUL","meta":{"configured":"0.0.0"},"lastSeen":1796219621084}

tuneable white range 153-454

## other things

### 500.67 remote controller gent

{"id":11,"type":"EndDevice","ieeeAddr":"0x00158d0009a600ec","nwkAddr":52772,"manufId":4632,"manufName":"Paulmann Licht GmbH\u0000","powerSource":"Battery","modelId":"50067","epList":[1],"endpoints":{"1":{"profId":260,"epId":1,"devId":2048,"inClusterList":[0,3,4096],"outClusterList":[4,3,6,8,768,4096],"clusters":{"genBasic":{"attributes":{"modelId":"50067","manufacturerName":"Paulmann Licht GmbH\u0000","powerSource":3,"zclVersion":3,"appVersion":2,"stackVersion":1,"hwVersion":16,"dateCode":"20160301","swBuildId":"2000-0001"}}},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":2,"stackVersion":1,"hwVersion":16,"dateCode":"20160301","swBuildId":"2000-0001","zclVersion":3,"interviewCompleted":true,"interviewState":"SUCCESSFUL","meta":{},"lastSeen":1796024353392}

### reported to add by users

https://github.com/Koenkk/zigbee-herdsman-converters/pull/4384
bulb, most like 503.94
{"id":40,"type":"Router","ieeeAddr":"0x00158d0005092b86","nwkAddr":12792,"manufId":4137,"manufName":"Paulmann lamp","powerSource":"Mains (single phase)","modelId":"CCT Light","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":268,"inClusterList":[0,4,3,6,8,5,768,65535,65535,4096,4111],"outClusterList":[25,4111],"clusters":{"genBasic":{"attributes":{"modelId":"CCT Light","manufacturerName":"Paulmann lamp","powerSource":1,"zclVersion":2,"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":16,"colorTempPhysicalMin":153,"colorTempPhysicalMax":454}},"genOnOff":{"attributes":{"onOff":1}}},"binds":[],"configuredReportings":[],"meta":{}},"242":{"profId":41440,"epId":242,"devId":102,"inClusterList":[33],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01","zclVersion":2,"interviewCompleted":true,"meta":{"configured":2},"lastSeen":1656235056077,"defaultSendRequestWhen":"immediate"}


https://github.com/Koenkk/zigbee2mqtt/issues/29472
https://github.com/Koenkk/zigbee-herdsman-converters/pull/11186
white bulb 50394
{"id":563,"type":"Router","ieeeAddr":"0x00158d00053c49e2","nwkAddr":39345,"manufId":4137,"manufName":"Paulmann lamp","powerSource":"Mains (single phase)","modelId":"CCT Light","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":268,"inClusterList":[0,4,3,6,8,5,768,65535,65535,4096,4111],"outClusterList":[25,4111],"clusters":{"genBasic":{"attributes":{"modelId":"CCT Light","manufacturerName":"Paulmann lamp","powerSource":1,"zclVersion":2,"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":16,"colorTempPhysicalMin":153,"colorTempPhysicalMax":454}},"genLevelCtrl":{"attributes":{}},"genOnOff":{"attributes":{"onOff":1}}},"binds":[],"configuredReportings":[],"meta":{"onLevelSupported":false}},"242":{"profId":41440,"epId":242,"devId":102,"inClusterList":[33],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":1,"stackVersion":1,"hwVersion":21,"dateCode":"20200710","swBuildId":"00.00.01","zclVersion":2,"interviewCompleted":true,"interviewState":"SUCCESSFUL","meta":{"configured":332242049},"lastSeen":1762337250130}


https://github.com/Koenkk/zigbee-herdsman-converters/pull/6544
```
```


500.47
{"id":45,"type":"Router","ieeeAddr":"0x00158d0007ed822a","nwkAddr":31411,"manufId":4632,"manufName":"Paulmann Licht GmbH","powerSource":"Mains (single phase)","modelId":"RGBW","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":269,"inClusterList":[0,4,3,6,8,5,768,4096],"outClusterList":[25],"clusters":{"genBasic":{"attributes":{"modelId":"RGBW","manufacturerName":"Paulmann Licht GmbH","powerSource":1,"zclVersion":3,"appVersion":19,"stackVersion":1,"hwVersion":16,"dateCode":"20190515","swBuildId":"1400-0001"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":31,"colorTempPhysicalMin":153,"colorTempPhysicalMax":370,"currentHue":8,"colorMode":1,"currentX":11167,"currentY":46464,"enhancedCurrentHue":21477,"currentSaturation":254,"colorTemperature":370}},"genLevelCtrl":{"attributes":{}},"genOnOff":{"attributes":{"onOff":0}}},"binds":[],"configuredReportings":[],"meta":{"onLevelSupported":false}},"242":{"profId":41440,"epId":242,"devId":97,"inClusterList":[33],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":19,"stackVersion":1,"hwVersion":16,"dateCode":"20190515","swBuildId":"1400-0001","zclVersion":3,"interviewCompleted":true,"meta":{"configured":332242049},"lastSeen":1739487899862}


92470 LED spots
{"id":28,"type":"Router","ieeeAddr":"0xa4c13800ab384367","nwkAddr":38924,"manufId":4632,"manufName":"Paulmann Licht GmbH","powerSource":"Mains (single phase)","modelId":"RGBW","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":269,"inClusterList":[0,3,4,5,6,8,768,4096,4111],"outClusterList":[25],"clusters":{"genBasic":{"attributes":{"modelId":"RGBW","manufacturerName":"Paulmann Licht GmbH","powerSource":1,"zclVersion":3,"appVersion":0,"stackVersion":2,"hwVersion":112,"swBuildId":"PIIC413"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":31,"colorTempPhysicalMin":153,"colorTempPhysicalMax":370,"currentHue":49,"colorMode":0,"colorTemperature":333,"startUpColorTemperature":65535,"currentSaturation":254}},"genOnOff":{"attributes":{"startUpOnOff":255,"onOff":0}},"genLevelCtrl":{"attributes":{"currentLevel":254}},"genIdentify":{"attributes":{"identifyTime":0}}},"binds":[{"cluster":768,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1},{"cluster":6,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1},{"cluster":8,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1}],"configuredReportings":[],"meta":{"onLevelSupported":false,"scenes":{"1_3":{"name":"Alarm","state":{"color_mode":"xy","state":"ON","brightness":254,"color":{"x":0.699,"y":0.3,"hue":0,"saturation":100},"color_temp":162}},"2_3":{"name":"Normal","state":{"color_mode":"color_temp","state":"ON","brightness":254,"color":{"x":0.4599,"y":0.4106,"hue":32,"saturation":82},"color_temp":370}}}}},"242":{"profId":41440,"epId":242,"devId":97,"inClusterList":[],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":0,"stackVersion":2,"hwVersion":112,"swBuildId":"PIIC413","zclVersion":3,"interviewCompleted":true,"meta":{"configured":332242049},"lastSeen":1739487853293}


500.47 controller
{"id":45,"type":"Router","ieeeAddr":"0x00158d0007ed822a","nwkAddr":31411,"manufId":4632,"manufName":"Paulmann Licht GmbH","powerSource":"Mains (single phase)","modelId":"RGBW","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":269,"inClusterList":[0,4,3,6,8,5,768,4096],"outClusterList":[25],"clusters":{"genBasic":{"attributes":{"modelId":"RGBW","manufacturerName":"Paulmann Licht GmbH","powerSource":1,"zclVersion":3,"appVersion":19,"stackVersion":1,"hwVersion":16,"dateCode":"20190515","swBuildId":"1400-0001"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":31,"colorTempPhysicalMin":153,"colorTempPhysicalMax":370,"currentHue":8,"colorMode":1,"currentX":11167,"currentY":46464,"enhancedCurrentHue":21477,"currentSaturation":254,"colorTemperature":370}},"genLevelCtrl":{"attributes":{}},"genOnOff":{"attributes":{"onOff":0}}},"binds":[],"configuredReportings":[],"meta":{"onLevelSupported":false}},"242":{"profId":41440,"epId":242,"devId":97,"inClusterList":[33],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":19,"stackVersion":1,"hwVersion":16,"dateCode":"20190515","swBuildId":"1400-0001","zclVersion":3,"interviewCompleted":true,"meta":{"configured":332242049},"lastSeen":1739487899862}

Paulmann RGBW Spots ( 92470 )
{"id":28,"type":"Router","ieeeAddr":"0xa4c13800ab384367","nwkAddr":38924,"manufId":4632,"manufName":"Paulmann Licht GmbH","powerSource":"Mains (single phase)","modelId":"RGBW","epList":[1,242],"endpoints":{"1":{"profId":260,"epId":1,"devId":269,"inClusterList":[0,3,4,5,6,8,768,4096,4111],"outClusterList":[25],"clusters":{"genBasic":{"attributes":{"modelId":"RGBW","manufacturerName":"Paulmann Licht GmbH","powerSource":1,"zclVersion":3,"appVersion":0,"stackVersion":2,"hwVersion":112,"swBuildId":"PIIC413"}},"lightingColorCtrl":{"attributes":{"colorCapabilities":31,"colorTempPhysicalMin":153,"colorTempPhysicalMax":370,"currentHue":49,"colorMode":0,"colorTemperature":333,"startUpColorTemperature":65535,"currentSaturation":254}},"genOnOff":{"attributes":{"startUpOnOff":255,"onOff":0}},"genLevelCtrl":{"attributes":{"currentLevel":254}},"genIdentify":{"attributes":{"identifyTime":0}}},"binds":[{"cluster":768,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1},{"cluster":6,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1},{"cluster":8,"type":"endpoint","deviceIeeeAddress":"0xe0798dfffec7b47c","endpointID":1}],"configuredReportings":[],"meta":{"onLevelSupported":false,"scenes":{"1_3":{"name":"Alarm","state":{"color_mode":"xy","state":"ON","brightness":254,"color":{"x":0.699,"y":0.3,"hue":0,"saturation":100},"color_temp":162}},"2_3":{"name":"Normal","state":{"color_mode":"color_temp","state":"ON","brightness":254,"color":{"x":0.4599,"y":0.4106,"hue":32,"saturation":82},"color_temp":370}}}}},"242":{"profId":41440,"epId":242,"devId":97,"inClusterList":[],"outClusterList":[33],"clusters":{},"binds":[],"configuredReportings":[],"meta":{}}},"appVersion":0,"stackVersion":2,"hwVersion":112,"swBuildId":"PIIC413","zclVersion":3,"interviewCompleted":true,"meta":{"configured":332242049},"lastSeen":1739487853293}


Paulmann Smart Home Zigbee 3.0 Base Coin RGBW spots from the set 924.66
{"type":"Router","ieeeAddr":"0xa4c13800ab37471e","manufId":4632,"manufName":"Paulmann Licht GmbH","powerSource":"Mains (single phase)","modelId":"RGBW","epList":[1,242],"appVersion":0,"stackVersion":2,"hwVersion":112,"zclVersion":3,"swBuildId":"PIIC413","endpoints":{"1":{"profId":260,"devId":269,"inClusterList":[0,3,4,5,6,8,768,4096,4111],"outClusterList":[25]}}}
