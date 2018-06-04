1. WINE

`sudo apt-get install wine`

`ls ~/.wine`

2. install KEIL

`wine MDK-523.exe`

`wine KEIL_Lic.exe`

3. config keil

`vim TOOLS.INI`, `add RTEPATH="C:\Keil_v5\ARM\PACK"`

4. install KEIL patch

`cp Keil.STM32F4xx_DFP.2.11.0.pack to .../PACK/KEIL/STM32F4xx_DFP/2.11.0`

5. install ST-Link

`git clone https://github.com/texane/stlink`

`sudo apt-get install build-essential pkg-config cmake autoconf automake autogen libusb-1.0`

`cd stlink`

`make`

`cd build/Release`

`sudo -s ./st-flash write cywee.bin 0x8000000`

6. COM log

`sudo apt-get install minicom`