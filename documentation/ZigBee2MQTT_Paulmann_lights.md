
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

https://github.com/Koenkk/zigbee-herdsman-converters/pull/11186
