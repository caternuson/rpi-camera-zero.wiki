# Basic Dump
```python
from picamera2 import Picamera2
picam2 = Picamera2()
picam2.configure("still")

print("-"*20)
info = picam2.camera_properties
for k,v in info.items():
    print(k, v)

print("-"*20)
info = picam2.camera_controls 
for k, v in info.items():
    a, b, c = v
    print(f'{k:20}:{a},{b},{c}')
```

# Camera Module 1
```
--------------------
Model ov5647
UnitCellSize (1400, 1400)
Location 2
Rotation 0
PixelArraySize (2592, 1944)
ColorFilterArrangement 2
PixelArrayActiveAreas [(16, 6, 2592, 1944)]
ScalerCropMaximum (0, 0, 2592, 1944)
SystemDevices (20749, 20737, 20738, 20739)
SensorSensitivity 1.0
--------------------
AnalogueGainMode    :0,1,0
HdrMode             :0,4,0
AwbEnable           :False,True,None
ScalerCrop          :(0, 0, 64, 64),(0, 0, 2592, 1944),(0, 0, 2592, 1944)
AeMeteringMode      :0,3,0
ExposureTime        :130,3066985,20000
FrameDurationLimits :63965,3067365,33333
SyncMode            :0,2,0
StatsOutputEnable   :False,True,False
Saturation          :0.0,32.0,1.0
SyncFrames          :1,1000000,100
CnnEnableInputTensor:False,True,False
AwbMode             :0,7,0
Contrast            :0.0,32.0,1.0
AeEnable            :False,True,True
Sharpness           :0.0,16.0,1.0
NoiseReductionMode  :0,4,0
ColourTemperature   :100,100000,None
AeFlickerPeriod     :100,1000000,None
AnalogueGain        :1.0,63.9375,1.0
ColourGains         :0.0,32.0,None
AeFlickerMode       :0,1,0
ExposureTimeMode    :0,1,0
AeExposureMode      :0,3,0
ExposureValue       :-8.0,8.0,0.0
Brightness          :-1.0,1.0,0.0
AeConstraintMode    :0,3,0
```

### Full Manual
```
AeEnable = False  # sets ExposureTimeMode and AnalogueGainMode to manual
AwbEnable = False
```

# Camera Module 2
```
--------------------
Model imx219
UnitCellSize (1120, 1120)
Location 2
Rotation 180
PixelArraySize (3280, 2464)
ColorFilterArrangement 0
PixelArrayActiveAreas [(8, 8, 3280, 2464)]
ScalerCropMaximum (0, 0, 3280, 2464)
SystemDevices (20749, 20737, 20738, 20739)
SensorSensitivity 1.0
--------------------
AnalogueGainMode    :0,1,0
HdrMode             :0,4,0
AwbEnable           :False,True,None
ScalerCrop          :(0, 0, 64, 64),(0, 0, 3280, 2464),(0, 0, 3280, 2464)
AeMeteringMode      :0,3,0
ExposureTime        :75,1238765,20000
FrameDurationLimits :47183,1238841,33333
SyncMode            :0,2,0
StatsOutputEnable   :False,True,False
Saturation          :0.0,32.0,1.0
SyncFrames          :1,1000000,100
CnnEnableInputTensor:False,True,False
AwbMode             :0,7,0
Contrast            :0.0,32.0,1.0
AeEnable            :False,True,True
Sharpness           :0.0,16.0,1.0
NoiseReductionMode  :0,4,0
ColourTemperature   :100,100000,None
AeFlickerPeriod     :100,1000000,None
AnalogueGain        :1.0,10.666666984558105,1.0
ColourGains         :0.0,32.0,None
AeFlickerMode       :0,1,0
ExposureTimeMode    :0,1,0
AeExposureMode      :0,3,0
ExposureValue       :-8.0,8.0,0.0
Brightness          :-1.0,1.0,0.0
AeConstraintMode    :0,3,0
```