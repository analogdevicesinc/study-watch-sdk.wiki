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
> |  [ad7156_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/ad7156_samples.py) |  Demonstrates the register read of AD7156 – cap sensor for touch as well as loading the configuration; It also shows how to write/read/erase device configuration block of the sensor. |
> |  [adpd_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/adpd_samples.py) |  Shows how the optical sensor ADPD4100 can be started for streaming and then stopped. It also highlights the various commands supported for the sensor. |
> |  [adxl_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/adxl_samples.py) |  Shows how the 3-axis accelerometer ADXL362 can be started for streaming and then stopped. It also highlights the various commands supported for the sensor. |
> |  [bcm_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/bcm_samples.py) |  Guide for starting and stopping of Body Composition Measurement application using AD5940 AFE. |
> |  [ecg_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/ecg_samples.py) |  Guide for starting and stopping of ECG stream application using AD8233/AD5940 AFE. |
> |  [eda_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/eda_samples.py) |  Guide for starting and stopping of EDA stream using AD5940 AFE. |
> |  [fs_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/fs_samples.py) |  Walks through the various functions supported by the file system on study watch. |
> |  [log.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/log.py) |  Steps to start/stop data logging to the NAND Flash and to download the logged data to PC. |
> |  [multi_stream_example1.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/multi_stream_example1.py) |  Code implementation of ECG + every wavelength (Green/Red/IR/Blue) of the optical sensor on slots F,G,H,I + Accelerometer + Temperature. |
> |  [multi_stream_example2.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/multi_stream_example2.py) | Code implementation of Impedance(EDA) + every wavelength (Green/Red/IR/Blue)  of the optical sensor on slots F,G,H,I + Accelerometer + Temperature. It also helps to format the EDA data to provide magnitude/phase of impedance and admittance. |
> |  [pedometer_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Shows the starting/stopping/subscribing to the step counting/pedometer application using the ADXL362 data. |
> |  [plot.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Demonstrates how to plot and view ADXL stream data. |
> |  [pm_samples.py](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Guide on all the system level functions such as setting the date/time, read chip IDs, system reset etc. |
> |  [ppg_samples.py ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Demonstrates the starting/stopping/configuring of heart rate measurement application. |
> |  [sqi_sample.py ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Demonstrates the streaming/subscribing and stopping/unsubscribing of the PPG Signal Quality Index algorithm. |
> |  [temperature_samples.py  ](https://github.com/analogdevicesinc/study-watch-sdk/blob/main/python/samples/pedometer_samples.py) |  Demonstrates the starting/stopping of temperature measurement application. |

## SDK Documentation

Documentation is located at - [SDK Documentation](https://analogdevicesinc.github.io/study-watch-sdk/python/)
