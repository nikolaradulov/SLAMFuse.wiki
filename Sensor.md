# Sensor class and related classes
![sensor](https://github.com/nikolaradulov/slambench/assets/115038680/4d9f94be-7f55-4bb1-a107-b53fa83edf23)
# SLAMFrame
### class SLAMFrame <br />
* **Attributes:** [**TimeStamp** Timestamp; **Sensor** *FrameSensor; **uint32_t** size_if_variable_sized_; **void** *data_;]

### class SLAMInMemoryFrame : public SLAMFrame <br />
* **Attributes:** [**void** *Data;]

### class DeserialisedFrame : public SLAMFrame
* **Attributes:** [**FrameBuffer **&buffer_; **FILE** *file_; **size_t** offset_;]
* Setter and Getter

### class SLAMFileFrame : public SLAMFrame <br />
* **Attributes:** [**callback_t** ProcessCallback; **std::string** filename;] <br />
  // typedef void (*callback_t)(SLAMFileFrame *, void *);

### class TxtFileFrame : public SLAMFileFrame <br />
* **Attributes:** [**pixelformat::EPixelFormat** input_pixel_format;]
* **void \*TxtFileFrame::LoadFile()** <br />
  // call LoadCameraFile() if FrameSensor is camera or depth type
* **void \*TxtFileFrame::LoadCameraFile()** <br />
  // load the data based on **filename** and **input_pixel_format**, if camera->PixelFormat != input_pixel_format, convert the data and return
### class ImageFileFrame : public SLAMFileFrame
* **void\* ImageFileFrame::LoadFile()** <br />
  // LoadPng() or LoadPbm() based on substr of filename
### Other Functions
* **template <typename DType> bool ParseElem(const std::string &str, DType &result);**
* **template<pixelformat::EPixelFormat input_format, pixelformat::EPixelFormat output_format> void\* ConvertPixels(void \*input, size_t pxl_count);**


