# Welcome!! This page documents Alex's journey to set up a mail server on a Raspberry Pi.
***
## Basic set up of Raspberry Pi before the start of Mail Server configuration.
* Tried to set up the wifi connection but was unable to do so due to prior settings done on the Pi.
* Proceed on to reinstall a new version of software(Raspbian Stretch) on to the Pi.
* Finally able to set up the wifi connection in the /etc/network/interfaces file for the Pi. 
* Done a basic configuration on the Pi using the command `raspi-config` to set up parameters such as date, time, language, region, etc..

## Choosing a Mail Transfer Agent

* Decided to try out citadel-suite after researching online.
* After the installation of citadel-suite, a lot of issues were detected. CLI constantly broadcast error messages related to citadel.
* Uninstalled citadel and switch over to using Postfix as the mail transfer client.
* The command for the installation of Postfix,
  * Firstly, `apt-get update` to update the list of available packages and their versions.
  * Secondly, `apt-get upgrade` to upgrade all the available packages to their latest versions.
  * Lastly, `apt-get install postfix` to install Postfix on the Pi.

## Setting up of Mail Server Part 1

* Found a guided tutorial on the setting up of mail server on Raspberry Pi; https://samhobbs.co.uk/raspberry-pi-email-server 
* Followed the tutorial to setup Postfix & Dovecot on the Pi.
* After reaching this step, able to send out emails but was blocked and resent back due to authentication error.
* After a few tries, able to send to my personal gmail spam folder.
* Unable to send email to the mail server because the address was not found.

## Setting up of Mail Server Part 2

* Set up a dynamic dns account on https://www.noip.com/ and created a new domain name.
* Point my home ip address to the domain name and also done port forwarding on my home router.
* Mail Server able to receive a few of the emails send from my personal gmail account, however the success rate is very very low.
* The emails received by the Mail Server were encrypted, showing that the Mail Server did not decrypt the emails received from gmail.

