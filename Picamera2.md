## Info
* [Github repo](https://github.com/raspberrypi/picamera2)
* [PDF Users Guide](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf)
* install via apt `sudo apt install -y python3-picamera2 --no-install-recommends`

## Hello Word
Basic example to capture an image to file.
```python
from picamera2 import Picamera2

picam2 = Picamera2()

picam2.configure("still")
picam2.start()
picam2.capture_file("demo.jpg")
picam2.stop()
```

## Manual Exposure
Basic example to capture an image to file.
```python
from picamera2 import Picamera2

picam2 = Picamera2()

picam2.configure("still")
picam2.controls.AeEnable = False
picam2.controls.AwbEnable = False
picam2.controls.ExposureTime = 10000  # time is us
picam2.start()
picam2.capture_file("demo.jpg")
picam2.stop()
```

## Set Image Size
Basic example to capture an image to file.
```python

```