***SDR Temp Junk Notes***


Hardware: NESDR SMArt  
* RTL2382U - The ADC and USB data pump. It is mated with one of the following three tuner chips.  
* E4000 - Tuner. 60MHz to 1700MHz  
Big List of SDR Applications: https://wiki.radioreference.com/index.php/SDR_Software_Applications and (dated) https://www.rtl-sdr.com/big-list-rtl-sdr-supported-software/, & http://www.chace-ortiz.org/umc/software.html  
Try SDRSharp, SDRConsole, CubicSDR, SDR#, SDR-Radio, HDSDR, Unitrunker, & For aircraft, try RTL1090 plus Virtual Radar Server.  
•	SDRSharp: http://www.airspy.com  
•	SDRConsole  
•	CubicSDR  
•	SDR#  
•	SDR-Radio   
•	HDSDR  
•	PDW (Paging decoder for monitoring POCSAG, FLEX, ACARS, MOBITEX & ERMES pager traffic): http://www.discriminator.nl/pdw/index-en.html and https://github.com/Discriminator/PDW  
•	Unitrunker: http://www.unitrunker.com/ (pager RF-to-text?).  Manuals at: http://utahradio.org/mediawiki/index.php/UniTrunker_Guide and http://www.unitrunker.com/windows.html and http://www.unitrunker.com/realtek.html  
Supported protocols (definitions at: http://wiki.radioreference.com/):  
o	APCO P25  
o	EDACS 4800  
o	EDACS 9600  
o	Motorola  
o	MPT1327  
•	SDRTrunk   
•	DMRDecode  
•	?? Digital Speech Decoder (software package)  

Think about directional antennas and band-specific antennas…  

Getting started on Linux: http://osmocom.org/projects/sdr/wiki/rtl-sdr  
GETTING THE RTL-SDR TO WORK IN WINDOWS 10: https://www.rtl-sdr.com/getting-the-rtl-sdr-to-work-on-windows-10/ 
And https://www.reddit.com/r/RTLSDR/comments/3fx5t4/windows_10_and_rtl2832r820t_quick_and_frustration/ 
USB Troubleshooting: http://www.unitrunker.com/zadig.html  
https://github.com/keenerd/rtl-sdr  
Check http://m3ghe.blogspot.com/p/adding-support-for-rtl-sdr-usb-dongles.html and http://m3ghe.blogspot.co.uk/p/installing-rtl-dongle-sdr-driver-using.html and https://answers.microsoft.com/en-us/windows/forum/windows_10-hardware/realtek-rtl2832u-tv-usb-dongle-not-working-with/d464f6e4-426a-4cde-bbee-0d270659af30?auth=1 for driver help.  
And Why isn't Windows finding my device? (Applies to Windows 10 also) http://windows.microsoft.com/en-US/windows-8/why-isnt-windows-finding-device .  

TRY: Search Windows settings for "Device Installation Settings" and turn Win 10 device driver auto updates off.  Turning it off stops Windows continually overwriting correct working drivers with wrong not working drivers.  

If the Windows update has failed to register and download the requisite drivers for the device, you can also use the vendor id of the device and look for it in the PCI Vendor and Device Lists.  FAQ: http://www.pcidatabase.com/  

Plug in the NESDR Smart and Windows 10 presents the following:  
 
Quick Start Guide: https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/ 
 https://www.rtl-sdr.com/tag/zadig/ 
and https://airspy.com/quickstart/  
* SDRSharp: https://airspy.com/download/  
* CUBIC SDR: https://github.com/cjcliffe/CubicSDR/ 

Installing the NESDR Smart: http://www.nooelec.com/store/qs/  
Download and install ZADIAG  
Driver Installation Procedure:  
1.    Plug your NESDR into an available USB port
2.    Open the 'NESDR Driver Installer', Zadig  
3.    Select 'List All Devices' from the 'Options' menu in Zadig  
4.    From the main dropdown, select the NESDR   
5.    Confirm the selected device has a USB ID of '0BDA 2838'  
6.    Press the big button to install drivers--button will either say 'Install Driver' or 'Replace Driver', depending on your Windows environment and settings. Either is fine  
VID: 0x0bda, PID: 0x2838, Tuner: E4000 (60MHz to 1700MHz), Device Name: ezcap USB 2.0 DVB-T/DAB/FM dongle (http://rtlsdr.org/hardware-usb)  

The Chips  
RTL2382U - The ADC and USB data pump. It is mated with one of the following three tuner chips.   
Elonics 4000 - Tuner. 60MHz to 1700MHz;  
FC0012 - Tuner 50MHz to 1000MHz ; Fitipower - no public information available.  
FC0013 - Tuner 50MHz to 1700MHz ; Fitipower - no public information available.  
R820T - Tuner 24MHz to 1850MHz ; Now the E4000 has gone this is the tuner to get as it's comparable in performance. It also seems to be cheaper overall.  

The RTL2832U  
The RTL2832U outputs 8-bit I/Q-samples, and the highest theoretically possible sample-rate is 3.2 MS/s, however, the highest sample-rate without lost samples that has been tested so far is 2.56 MS/s. The frequency range is highly dependent of the used tuner, dongles that use the Elonics E4000 offer the widest possible range.  RTL2382U driver source code: http://cgit.osmocom.org/rtl-sdr/tree/src.  Device driver header definitions, see rtl-sdr in: http://cgit.osmocom.org/rtl-sdr/tree/include/.   

The E4000  
“The E4000 is a highly integrated multi‐band RF tuner IC implemented in CMOS, ideal for digital TV and radio broadcast receiver solutions. The digitally programmable multi‐band tuner architecture allows the user to re‐configure the RF front end for different broadcast standards.”  
Data sheet: http://www.superkuh.com/gnuradio/Elonics-E4000-Low-Power-CMOS-Multi-Band-Tunner-Datasheet.pdf.  Elonics E4000 tuner driver source: http://cgit.osmocom.org/rtl-sdr/tree/src/tuner_e4k.c.  Device driver header definitions: http://cgit.osmocom.org/rtl-sdr/tree/include/tuner_e4k.h  
•	DVB‐T (174‐240MHz, 470‐858MHz)  
•	CMMB Terrestrial (470‐858MHz)  
•	D‐TMB (174‐240MHz, 1452‐1492MHz)  
•	ISDB‐T (470 – 862MHz)  
•	DVB‐H (470 – 858MHz, 1672‐1678MHz)  
•	T‐DMB (174 – 240MHz, 1452 – 1492MHz)  
•	DAB/DAB+ (174 – 240MHz, 1452 – 1492MHz)  
•	GPS L1 band (1575MHz) – (with additional LNA)  
•	FM radio (64 – 108MHz)  


Ultimately, the device may show up under different names -- as R820T Generic RTL2832U OEM (0) in SDRSharp, RTL2838UHIDI in HDSDR and EZCAP USB 2.0 RTL2838UHIDIR R820T in SDR Console.  
Active SDR Blog: http://www.superkuh.com/rtlsdr.html (RTL-SDR and GNU Radio)  
rtlsdr.org wiki: http://rtlsdr.org/   
osmocom.org git repositories: http://cgit.osmocom.org/.   
Welle.io DAB/DAB+ Receiver  
ModeSDeco2 ADS-B/Mode-S Decoder from Sergey Serov  
ACARS Decoder from Thierry Leconte  
Linrad from Leif Asbrink SM5BSZ  
Simon Brown’s SDR-Console  
HDSDR  
GQRX  
Unitrunker  
ExtIO Plugin by Andrea Montefusco IW0HDV  
GNU Radio Live DVD (AirSpy support based on Ubuntu Linux 14.04.4 LTS, 64-bit edition)  
SDRdaemon Utility to send I/Q samples read from a SDR device over the network via UDP  
GNU Radio Win64 binaries with airspy support see also build scripts on github  
SDR-J DAB, WFM and SDR programs with airspy support  
URH Universal Radio Hacker (The Ultimate Radio Hacker Tool with native AirSpy support since 21 April 2017)  
https://forums.radioreference.com/  
 
Get SDRSharp from AirSpy Downloads: https://airspy.com/download/  
See the section: “Windows SDR Software Package”  
 This repository contains the history of the pci.ids file, which is automatically generated from the PCI ID Database at http://pci-ids.ucw.cz/: https://github.com/pciutils/pciids   
https://answers.microsoft.com/en-us/windows/forum/windows_10-hardware/realtek-rtl2832u-tv-usb-dongle-not-working-with/d464f6e4-426a-4cde-bbee-0d270659af30?auth=1  


