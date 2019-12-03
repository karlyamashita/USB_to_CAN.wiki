Welcome to the USB_to_CAN wiki!

### Description
The USB to CAN bus analyzer software, CAN-X, uses a couple hardware devices.
* ST [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html) kit
* Mikro Elektronika [STM32F4-Discovery Shield](https://www.mikroe.com/stm32f4-discovery-click-shield).
* The software can be found here https://github.com/karlyamashita/CAN-X

### Firmware
The Firmware for the STM32F407 is mostly done. I'm still working on the uart interface for debugging purposes. It'll show CAN messages received as well. The STM32F407 uses Custom HID for the USB which runs at Full Speed. There is no need to install drivers. The STM is running at 42 mHz for ABP1 peripheral. I used a CAN bus baud rate calculator from http://www.bittiming.can-wiki.info/
I used Seg1=11 and Seg2=2 throughout all the baud rates. I only change the prescaler for the different baud rates.  
I will upload the source code soon after i get the uart debugging finished.

### Software
The CAN bus analyzer software can be found here https://github.com/karlyamashita/CAN-X