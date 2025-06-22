## Info
* [Github repo](https://github.com/raspberrypi/picamera2)
* [PDF Users Guide](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf)
* install via apt `sudo apt install -y python3-picamera2 --no-install-recommends`
* to turn off libcamera debug output:
  * `export LIBCAMERA_LOG_LEVELS=3`
  * Log level values:
    * "0" - DEBUG
    * "1" - INFO
    * "2" - WARN
    * "3" - ERROR
    * "4" - FATAL 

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
from picamera2 import Picamera2

picam2 = Picamera2()

config = picam2.create_still_configuration( {"size":(1920, 1080)} )

picam2.configure(config)
picam2.start()
picam2.capture_file("demo.jpg")
picam2.stop()
```    

## Manual and Set Image Size
Basic example to capture an image to file.
```python
from picamera2 import Picamera2

picam2 = Picamera2()

config = picam2.create_still_configuration( {"size":(1920, 1080)} )
picam2.configure(config)

picam2.controls.AeEnable = False
picam2.controls.AwbEnable = False
picam2.controls.ExposureTime = 10000

picam2.start()
picam2.capture_file("demo.jpg")
picam2.stop()
```