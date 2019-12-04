Welcome to the USB_to_CAN wiki!

### Description


### Hardware
The USB to CAN bus analyzer software, CAN-X, uses a couple hardware devices to communicate with.
* ST [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html) kit
* Mikro Elektronika [STM32F4-Discovery Shield](https://www.mikroe.com/stm32f4-discovery-click-shield).
* The CAN-X software can be found here https://github.com/karlyamashita/CAN-X

### Firmware
The Firmware for the STM32F407 is mostly done. I'm still working on the uart interface for debugging purposes. It'll show CAN messages received as well. The STM32F407 uses Custom HID for the USB which runs at Full Speed. There is no need to install drivers. The STM is running at 42 mHz for ABP1 peripheral. I used a CAN bus baud rate calculator from http://www.bittiming.can-wiki.info/
I used Seg1=11 and Seg2=2 throughout all the baud rates. I only change the prescaler for the different baud rates.  

### libraries
You'll need to pull the common libraries from here https://github.com/karlyamashita/common_libraries. 

These libraries are common for many of my past projects. Instead of copying them from one project to another I just link to them in Keil or in STM32-IDE (Formally Atollic True Studio). You'll have to show STM32-IDE where the commom_libraries folder is. 

Add path to CommonLibraries folder
![path to include files](https://i.imgur.com/ItnTrug.jpg)

Link Folder to CommonLibraries folder
![source files location](https://i.imgur.com/wOE1Rko.jpg)

I've already linked to the CommonLibraries folder as indicated
![CommonLibraries linked](https://i.imgur.com/IaRFKxC.jpg)