**************************************************************************************
* # Installation Raspberry pi 3
**************************************************************************************
# Source

## 1. IOT binary

* iot_dbp (to manage database)
* iot_zb  (to manage firmware NXP JN5169)
* iot_ci  (to manage control interface)

## 2. MQTT

* zbmqtt.py (to manage mqtt protocol with websockets)
* zbmqtt_log.py (to manage mqtt protocol with websockets and logging csv)


# Preliminary

PYTHON

package to install (pip3 install <package>)

* paho (version 1.4.0 and upper)
* pydispatcher (version 2.0.5 and upper)
* psutil (version 5.6.3 and upper)

MQTT
to install mosquitto with websockets


[mosquitto_websocket](https://gist.github.com/smoofit/dafa493aec8d41ea057370dbfde3f3fc)


# FIRMWARE

In linux, you can use the programmer stand alone from NXP

[programmer_nxp](https://github.com/Jerome-PS/JennicModuleProgrammer/tree/master/Source)

In Windows, you can use the programmer from beyond studio environnement

# BOOT

we can use two methods (rc.local or systemd)

see script directory
copy rc.local in /etc

# INSTALLATION

copy binary iot_ci,iot_dbp,iot_ci in /usr/local/bin

copy zbmqtt_log.py in /home/pi/Documents

create a directory "iot" in /usr/share

do chmod 777













