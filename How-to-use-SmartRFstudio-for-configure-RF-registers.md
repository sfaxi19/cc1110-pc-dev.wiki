## Preparation steps:
* Install SmartRf Studio 7
* Download [srfexp_rf_settings_cc1110-dev.xml](https://gist.github.com/sfaxi19/14ef46026ec81dc500d2a94918426937)
* Copy file ```srfexp_rf_settings_cc1110-dev.xml``` to ```<installation_dir>\SmartRF Tools\SmartRF Studio 7\config\codeexport```<br> 
(e.g. C:\Program Files (x86)\Texas Instruments\SmartRF Tools\SmartRF Studio 7\config\codeexport).
* ***Restart SmartRf Studio***
## Configure RF registers by SmartRf Studio:
1. Run SmartRF Studio and open ***Device control panel*** for your device (CC1110 module)
2. Switch to ***Expert mode*** and tick on ***View->Register View*** and ***View->RF Parameters***
![View registers](https://raw.githubusercontent.com/wiki/sfaxi19/cc1110-pc-dev/resources/1.jpg)
3. Make changes to the ***RF parameters***
![View registers](https://raw.githubusercontent.com/wiki/sfaxi19/cc1110-pc-dev/resources/2.jpg)
5. Press ***Register Export*** to export registers
![View registers](https://raw.githubusercontent.com/wiki/sfaxi19/cc1110-pc-dev/resources/3.jpg)
6. Choose ***RF settings cc1110-dev*** template
![View registers](https://raw.githubusercontent.com/wiki/sfaxi19/cc1110-pc-dev/resources/4.jpg)
7. Selection all registers
![View registers](https://raw.githubusercontent.com/wiki/sfaxi19/cc1110-pc-dev/resources/5.jpg)
8. Done. Save autogen function to your code. And use it for init radio ***settings*** like ***InitSpeed500kbps*** from [example_rx.cpp](https://github.com/sfaxi19/cc1110-pc-dev/blob/master/example_rx.cpp) example code.