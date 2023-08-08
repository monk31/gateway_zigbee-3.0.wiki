
# Definition TOPIC

In configuration IOT/ON OFF
select broker parameter 
Host          : adress broker
port          : 1883

## Publish

to publish a topic from smartphone to Gateway, the first string must be "cmd" or "ctrl" 

cmd/permit/23        : to permit join the network , during 180 s you can appairing your device

                      smart plug Xiaomi : press 5 s  , a  light blue indicate the appairing of the smart plug
                      temperature       : press 5 s  , the light blue must blinking when a temperature object is appairing
                      lamp              : use a dimmer switch phillips off light link to appair your lamp. Use the tools from NXP for this setting

when the device join the network, it contains a "id" whose the number depend of the order which the device is appear

cmd/reset/0         : to reset the zcb 

cmd/reset/1         : to erase the database and factory reset

ctrl/plug/id     : to active smart plug (id see definition)

ctrl/lmp/id      : to switch on light (id see definition)

cmd/device         : to request the list of device in the network

## Subscribe

to subscribe  a topic from Gateway to smartphone , the writing rule is 

sensor/state/id  : to read feedback state of device (lamp or plug) (id see definition)

sensor/power/id  : to read power measurement from smart plug (id see definition)
CAUTION : the value is limited to 200 W (TODO in future version)

sensor/tmp/id    : to read temperature from sensor (id see definition)

sensor/hum/id   : to read humidity from sensor (id see definition)




