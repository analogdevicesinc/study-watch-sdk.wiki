# Python SDK
## Description
<p align="justify">
The ADI Study Watch provides an object-oriented interface for interacting with ADI's VSM study watch platform. User application can use the SDK to receive complete bytes packets over a physical interface (USB or BLE) and decode it. The functionality is organized into applications, manages the sensors, system-level functionality (i.e. file system), and algorithms. The hierarchy of objects within the SDK mirrors the applications present on the device. Each application has its own object within the SDK hierarchy, which is used to interact with that application.</p>

## Brief guide on using the SDK
* Firmware Setup - To set up firmware for the Study Watch follow the steps provided in [Firmware Upgrade Guide](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/firmware/Study_Watch_Firmware_Upgrade.pdf)

* Getting started with SDK - For details click [Using SDK](https://github.com/analogdevicesinc/study-watch-sdk/tree/main/python#study-watch-python-sdk)

## Sample Implementations

> |  File Name |  Description |
> |---|---|
> |  [ad7156_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/ad7156_samples.py) |  AD7156 is cap sensor used for touch detection. Code implementation of quickstart and each function within the application. |
> |  [adpd_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/adpd_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [adxl_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/adxl_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [bcm_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/bcm_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [ecg_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/ecg_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [eda_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/eda_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [fs_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/fs_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [log.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/log.py) |  Code implementation of - How to log streaming data in the watch. |
> |  [multi_stream_example1.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/multi_stream_example1.py) |  Code implementation of ECG + every wavelength of the optical sensor (F,G,H,I) + Accelerometer + Temperature. |
> |  [multi_stream_example2.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/multi_stream_example2.py) |  Code implementation of Impedance + every wavelength of the optical sensor (F,G,H,I) + Accelerometer + Temperature. |
> |  [pedometer_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [pm_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [ppg_samples.py ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [sqi_sample.py ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Code implementation of quickstart and each function within the application. |
> |  [temperature_samples.py  ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Code implementation of quickstart and each function within the application. |

## SDK Documentation

Documentation is located at - [SDK Documentation](https://analogdevicesinc.github.io/study-watch-sdk/python/)
