## Step 1. Hardware Purchase List

* MLX90614, store in USA [Amazon](https://www.amazon.com/hiletgo-mlx90614-infrarrojos-Sensor-temperatura-Arduino/dp/B071VF2RWM/ref=sr_1_1_sspa?__mk_es_US=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=mlx90614&qid=1606279926&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyRjVROEpaWk1DU0tYJmVuY3J5cHRlZElkPUEwNzI2NDE0MzBHSEYxR0MyV1JZRiZlbmNyeXB0ZWRBZElkPUEwMzMxODc2M0xVTFpHTjhGM0FOUiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) and Perú [Mundo Raspberry](https://www.facebook.com/mundo.Raspberry)
* ESP32-38PINOUT, store in USA [Amazon](https://www.amazon.com/HiLetgo-ESP-WROOM-32-Development-Microcontroller-Integrated/dp/B0718T232Z/ref=sr_1_1_sspa?dchild=1&keywords=esp32&qid=1605923183&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzUjlBUEtGNlNaWVBCJmVuY3J5cHRlZElkPUExMDMxMjIwMzc3WjZOTE1OV1pISCZlbmNyeXB0ZWRBZElkPUEwMjA4NDMxMk8zUVNWVlRSVEExTiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) and Perú [Mundo Raspberry](https://www.facebook.com/mundo.Raspberry)
* 4 x Jumper Wires Femmale to Female
* 1 x Micro USB Cable

## Step 2. Review Architecture Diagram

* [Architecture Diagram](https://github.com/Agro-iot/iot2tangle.lima/wiki/Architecture-Diagram)

## Step 3. Circuit Connection

* Please refer to [Hardware Components](https://github.com/Agro-iot/iot2tangle.lima/wiki/Hardware-Components) and [Circuit Diagram](https://github.com/Agro-iot/iot2tangle.lima/wiki/Circuit-Diagram)
* After circuit connection, you should have something similar to:  

![mlx_esp32_small](https://user-images.githubusercontent.com/42292104/100285481-f764fa80-2f3e-11eb-8d67-2d4a408aae92.jpg)

## Step 4. Setup Dev Environment

* Setup Virtual Machine (Ubuntu Server 20.04 LTS, at least 50 GB of storage)
* Install [IOTA Hornet](https://github.com/nuriel77/hornet-playbook#installation)
* Install [Streams-HTTP-Gateway](https://github.com/iot2tangle/Streams-http-gateway)
* Install [Keepy](https://github.com/iot2tangle/Keepy)
* Install [ESP32 Repositories](https://github.com/Agro-iot/iot2tangle.lima/tree/main/esp32-http-sender)

## Step 5. Run the Code

* Start [IOTA Hornet](https://github.com/nuriel77/hornet-playbook#hornet-controller-app)
* Start **Streams-HTTP-Gateway**  
Go to the directory and run the command `cargo run --release`  
The output will be something like this:  
`>> Starting....`  
`>> Listening on http://0.0.0.0:8080`
* Start **Keepy**  
Go to the directory and run the command `node keepy.js`  
The output will be something like this:  
`>> Server listening on port 3002`
* Run [ESP32 code and debug](https://github.com/Agro-iot/iot2tangle.lima/tree/main/esp32-http-sender#4-compile-and-download-the-firmware)

**DEMO**

![running_debugging_esp32_animation](https://user-images.githubusercontent.com/42292104/100288480-c38cd380-2f44-11eb-9e04-360201bb182b.gif)
