# OG Home Automation Project

First let me say this has been some undertaking. The network is taken care of by Ubiquity network switches separate VLANS for security cams, media (Kodi, Chromecast, etc..) and normal traffic including automation devices (may create separate VLAN later for them.


## Project Overview

Every device in my house will be converted to run on DC or Propane if at all possible, even my HVAC. For my automation, trying to keep it simple and develop everything running on either Raspberry PIs or NodeMCU ESP-12Es. Trying to maintain only MQTT as the transport protocol for all home automation. I also have to be very careful with frequencies because I do a lot of work with Drones and use very powerful transmitters (2W sometimes) in the 433MHz, 1.2GHz, 2.4GHz, 5GHz and 900Mhz ranges. 

Ok, let's get into the weeds a little on my setup.

### Home Network

I use a Ubiquity [16 Port 150w POE+](http://amzn.to/2ndHfx4) and their [8 Port 150w POE+](http://amzn.to/2mgARRC) for my backbone. For my home WiFi network i use various Ubiquity access points. Their [UAP-AC-PRO-US](http://amzn.to/2mXJy6N) is mainly for my house area. I use their [BulletM2 Titanium 2.4GHz 802.11n/g](http://amzn.to/2njsIg9) and [NanoStation loco M5](http://amzn.to/2lRyB7d) to cover the rest of my 10 acres. My Internet connection is a 20MB down and 2MB up DSL by CenturyLink (POS Provider but my only option). I use the [Ubiquity Security Gateway (USG)](http://amzn.to/2lRBHZ0) to connect to my DSL Modem to provide Firewall and DMZ functionality.

I also use Ubiquitys' UniFi Security Video solution. I did not purchase their network video recorder [UVC-NVR](http://amzn.to/2mXMG2x) instead I purchased an [Intel NUC NUC5CPYH](http://amzn.to/2ntTMIN) and run Windows 10 on it with the UniFi Video [Unifi Video Software Win 7/8](https://www.ubnt.com/download/unifi-video) (works on Win 10). I use two different of their cameras the [UVC-G3](http://amzn.to/2mgDzqg) and their [UVC-G3-DOME](http://amzn.to/2mBi8Tl). They are POE+ so no need for separate power source when plugged into their POE+ switches. I use and internal 120G SSD and 8G Ram in the Intel NUC but it is a BAD idea to record video to an SSD drive plus 120G isn't very much room. Instead I use and external [WD Purple 4TB Surveillance Hard Disk Drive](http://amzn.to/2mgiKeM) connected via the [Cable Matters USB 3.0 SATA Hard Drive Docking Station](http://amzn.to/2njEk2T). With 4 cameras recording 30FPS 1080p I can record video and sound for months.

### Network Clients and Servers
We probably have 7 Macs around the house and untold iPhones, iPads, etc.. (A big Mac family). Before any haters jump in, I've been a Systems Engineer for 30 years. I don't mind fixing other peoples stuff (Windows), I just like mine to work when I get home. I use a MAC Mini (Mid 2011) 8 Gigs of Ram to run OS/X Server with various services including Plex Media Server. For our TVs we use Raspberry PI3s with OSMC (Kodi/XBMC). We use Google Home to drive the kids crazy and for voice control of our automation devices via HA-Bridge and OpenHab. I'll get into the specific servers and devices used for automation later. 

### My Home Lights

I wanted to use 12v strip lights where at all possible, although I run most at 10v since it uses about half the power for the same brightness, approximately 1A per 16 foot strip. Primarily I use the [SUPERNIGHT 300LED Cool White LED Strips](http://amzn.to/2mgyazl) when possible. I use various other 12v LED lights but these are mostly used throughout the house.

### OpenHab

Currently, I'm using version 1 of OpenHab. The primary reason is it has more documentation on it than OH2. I'm sure down the road I will convert but for now this seemed like the best option. You may want to go with OH2 since I started over a year ago and OH2 was new at the time. My OpenHab server runs on a Raspberry PI3 with Raspian Noobs. I also run the MQTT Broker and HA-Bridge on this RPi3. I felt it was necessary to run all three on the same RPi3 since they do most of their communications internally between themselves. Taking up extra network bandwidth and processor overhead did not make sense when the PI3 could easily run all three.

### MQTT Broker / Clients

As stated above my MQTT Broker is running on the same PI3 as my OH server and HA-Bridge. At the client side I use PI3 with MQTT client and [sensorReporter by rKoshak](https://github.com/rkoshak/sensorReporter). This Pi3 connects via a logic leveler to the SainSmart 16 Channel Relay Board which switches on and off the lights, outlets, water source, etc.


 

### Under Construction (Not ready to read yet)


I have already begun adding 12v lights, strips mostly but other LEDs also, to the house and outside. 

My Macs, monitors, speakers (gotta find that humm), lights, everything is powered DC. I use 16 Channel 12v 30A Power Distribution Box19 12v power supplies (30A) with 2A fused circuits (string some together if I need more than 2A). Solar panels and banks are coming, for now powering with AC:DC converters. Later will be native 48V main trunk in house with DC:DC regulators at each distribution box instead of AC:DC converters.

I have a few caseta wireless light switches in a few rooms that are still AC and a smart bridge pro (eventually hope to get rid of them when whole house is 12v).

We probably have 7 Macs around the house and untold iPhones, iPads, etc.. (A big Mac family). Before any haters jump in, I've been a Systems Engineer for 30 years. I don't mind fixing other peoples stuff (Windows), I just like mine to work when I get home. LOL :slight_smile:

So here is what I'm thinking, please jump in with recommendations.

I have one Mac Mini with SSD and 8g that is my main computer (Jarvis, NOT) I'm thinking AVA instead. :slight_smile: She is upgraded to Mac Sierra with a workaround to get Siri to voice activate to work. We have about 6 TVs all running Kodi powered by Mac Mini (a couple on Raspberry PI 3). All devices including lights, computers, monitors, outlets, etc will run through SainSmart 16 Channel Relay (10Amps/channel)11 with Raspberry PI 3 controlling each bank (maybe multiple banks).

I spend a lot of time and money on Adafruit, etc. building drones, for fun and precision agriculture mapping, etc.. so I'm not afraid of a soldering gun and putting together custom sensors, etc. Built some basic ones using Pi Zeros and various components already. I'm just unschooled in OpenHab and while I love a good puzzle I need to jumpstart at least to a good selection of hardware to use for my scenario and protocols, etc.

My goal is to use OpenHab running on AVA (main Mac Mini) this will basically monitor and control the whole house, including 10 acres and tie into managing the solar setup coming. I hate to say it, but almost like a Jarvis (arrggh).

As backups to voice activation (which we all know still sucks), I was thinking in the old switch locations I replace them with pi zeros and a sainsmart single relays. Then I can have complete control either via Siri or manual switch backups.

Update: No need to put relays on pi zeros at the switch location. I can just have them sent an MQTT msg to the Broker and turn off the main relay in the distribution box. Saves cost on wires, relays and you can then put it anywhere!

I want this to be as all inclusive as possible and then some. So open source is important with a strong base following. I would prefer not to cloud any if possible. All contained locally.

Questions I have are:

Which is the best, most open protocol that also has some fair amount of stability and reliability to it?

Most of mine will be sending signals to remote PI 3s at distribution boxes to either turn on or off a relays. I will have the need for sensors, cameras, etc..

OH Yeah I have to keep in mind that I also do a lot of work with drones and often use very powerful transmitters (2W sometimes) in the 433MHz, 1.2GHz, 2.4GHz, 5GHz and 900Mhz ranges.

More to come soon below is a quick pic of my MDF (messy I know).. You don't see all the HD below or the MAC Minis (converted to 12v) running various home server functions, iCloud server, Plex, etc..


### My Messy MDF:

![](http://asdfi.com/github/images/mdf1.jpg)