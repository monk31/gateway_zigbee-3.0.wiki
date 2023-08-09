
To debug application iot_zb,iot_ci etc ... a variable environnement must be active

in the files zcb_main.c, ci_main.c : uncomment define MAIN_DEBUG
and launch process manually to see logging message


To debug application python uncomment logging.info message
launch process python zbmqtt_log.py manually to see logging (python3 zbmqtt_log.py --mqtt_host 192.168.X.XX --mqtt_port 1883)

To debug firmware NXP control bridge

modify Makefile to use UART1

# Define which UART to use for HW debug
# DEBUG_PORT ?= UART1
# DEBUG_MODE ?= SWD
