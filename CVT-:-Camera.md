[Back to Home](Open%20MV%20H7%20Documentation)

# CVT : Camera

This page covers the OpenMV H7+ camera hardware and how to adjust the hardware using software.

## Camera Hardware Details
- TODO: Sensor specifications (pixel size, color depth, max FPS, etc.)
- TODO: Lens information and FOV.
- TODO: Camera connectors (USB, pins, etc.) relevant to software control.

## Image Formats

Use `sensor.set_pixformat(sensor.____)` to set the image format captured by the camera.  
Each format has different bit depth, color handling, and performance characteristics.

---

#### **sensor.GRAYSCALE**
- **Bits per pixel:** 8  
- **Description:** Stores brightness (luminance) only — no color data.  
- **Best for:**  
  - Machine vision or computer vision tasks where color isn’t needed (edge detection, line following, etc.)  
  - Maximizing frame rate and minimizing memory usage.

---

#### **sensor.RGB565**
- **Bits per pixel:** 16 (5 bits red, 6 bits green, 5 bits blue)  
- **Description:** Standard 16-bit color format used for displaying or saving color images.  
- **Best for:**  
  - General-purpose color imaging and display.  
  - Applications needing accurate colors with moderate resource use.

---

#### **sensor.BAYER**
- **Bits per pixel:** 8  
- **Description:** Raw color data directly from the camera’s Bayer filter — each pixel records only one color (R, G, or B).  
- **Best for:**  
  - Custom color processing or demosaicing.  
  - Saving bandwidth or storage while retaining full sensor data.

---

#### **sensor.YUV422**
- **Bits per pixel:** 16 (8 bits Y1, 8 bits U, 8 bits Y2, 8 bits V per two pixels)  
- **Description:** Stores brightness (Y) for each pixel and shared color (U, V) for every two pixels.  
- **Best for:**  
  - Video streaming or real-time processing.  
  - Applications where brightness accuracy is important but full color precision isn’t.

---

#### **sensor.JPEG**
- **Bits per pixel:** Variable (compressed)  
- **Description:** Encodes the image as a compressed JPEG — not raw pixel data.  
- **Best for:**  
  - Saving or transmitting still images.  
  - Minimizing file size when direct pixel access isn’t required.

---

## Frame Sizes

Use `sensor.set_framesize(sensor.____)` to select the camera resolution.  
Only frame sizes supported on the H7+ OV5640 are listed below:

| Constant   | Resolution (WxH) |
|-----------|-----------------|
| `QQVGA`    | 160x120         |
| `QCIF`     | 176x144         |
| `QVGA`     | 320x240         |
| `CIF`      | 352x288         |
| `VGA`      | 640x480         |
| `SVGA`     | 800x600         |
| `XGA`      | 1024x768        |
| `HD`       | 1280x720        |
| `UXGA`     | 1600x1200       |
| `FHD`      | 1920x1080       |
| `QXGA`     | 2048x1536       |
| `QHD`      | 2560x1440       |
| `WQXGA`    | 2560x1600       |
| `WQXGA2`   | 2592x1944       |

---

## Other Image settings
- sensor.get_framsize(int: ) - gets the framsize
- sensor.set_framerate(int: ) - limits the framerate. Camera will always try to run at max framerate (sensor.get_framerate() > int
- sensor.set_windowing(Tuple[int int int int] || tuple[int, int]) - essentially digital zoom (sensor.get_windowing) > tuple
- sensor.set_gainceiling(int) - 2, 4, 8, 16, 32, 64, or 128. Reduces noise in dark images. Useful for sun? (sensor.get_gainceiling) > int
- sensor.set_brightness(int) -3 to +3. Again could be useful when looking at the sun
- sensor.set_saturation(int) -3 to + 3
- sensor.set_quality(0-100) sets compression quality for jpeg

 
