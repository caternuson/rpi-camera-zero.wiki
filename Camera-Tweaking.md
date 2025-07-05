> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

# Metadata
```
SensorTimestamp:775637527000
ExposureTime:33965
ColourGains:(1.1910111904144287, 1.7060599327087402)
ColourCorrectionMatrix:(2.0302140712738037, -0.46481627225875854, -0.5653979182243347, -0.5529754757881165, 1.9764388799667358, -0.4234634041786194, -0.08078404515981674, -0.9919194579124451, 2.0726935863494873)
FrameDuration:63965
SensorBlackLevels:(1024, 1024, 1024, 1024)
DigitalGain:1.00032377243042
AeState:2
AnalogueGain:4.0
ColourTemperature:3405
Lux:217.6350860595703
FocusFoM:3181
ScalerCrop:(0, 0, 2592, 1944)
FrameWallClock:1751735888967648
```

```python
picam2.start()
while True:
    print(picam2.capture_metadata())
```

