# Hardware-in-the-loop 5G simulation with OpenAirInterface, USRP and Carla
A hardware-in-the-loop (HIL) 5G system integrating OpenAirInterface (OAI), USRP radios, and the CARLA simulator. This setup enables somewhat realistic evaluation of the self driving vehicle platooning performance with 5G. Application level data is exchanged using MQTT over OAI link.

A demo can be found [here](https://www.youtube.com/watch?v=yRyNShY_WN0).

## Setup
![HIL Architecture Diagram](pics/hil_arch.drawio.png)
![Test Setup Photo](pics/test_setup_pic.jpeg)

## End-to-End Latency

![E2E Latency (32)](pics/e2e_32.png)
![E2E Latency (320)](pics/e2e_320.png)
![E2E Latency (32k)](pics/e2e_32k.png)
![E2E Latency Histogram](pics/e2e_hist.png)

## End-to-End Jitter

![E2E Jitter (32)](pics/e2e_jitter_32.png)
![E2E Jitter (320)](pics/e2e_jitter_320.png)

3200*

![E2E Jitter (3200)](pics/e2e_jitter_3200.png)

## Uplink Latency

![UL Latency](pics/ul_lat.png)
![UL Latency (3200)](pics/ul_lat_3200.png)

## Downlink Latency

![DL Latency](pics/dl_lat.png)
![DL Latency (3200)](pics/dl_lat_3200.png)

## Core Network Latency

![CN Latency](pics/cn_lat.png)
![CN Latency (3200)](pics/cn_lat_3200.png)

## Summary

![Latency Boxplot](pics/boxplot.png)
