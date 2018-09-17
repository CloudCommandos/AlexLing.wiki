**# Welcome!! This page documents Alex's journey to set up a mail server on a Raspberry Pi.****
***
**## Basic set up of Raspberry Pi before the start of Mail Server configuration.**
***
* Tried to set up the wifi connection but was unable to do so due to prior settings done on the Pi.
* Proceed on to reinstall a new version of software(Raspbian Stretch) on to the Pi.
* Finally able to set up the wifi connection in the /etc/network/interfaces file for the Pi. 
* Done a basic configuration on the Pi using the command `raspi-config` to set up parameters such as date, time, language, region, etc..

***


**## Choosing a Mail Transfer Agent**
***
* Decided to try out citadel-suite after researching online.
* After the installation of citadel-suite, a lot of issues were detected. CLI constantly broadcast error messages related to citadel.
* Uninstalled citadel and switch over to using Postfix as the mail transfer client.
* The command for the installation of Postfix,
* * Firstly, `apt-get update` to update the list of available packages and their versions.
* * 


