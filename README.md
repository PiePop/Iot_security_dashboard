Hello my name is Scotty Shouldice and this is a IoT security dashboard for water sensors.
I made this through an externship with the company Hydroficient, in which I learned the steps in creating this dashboard to be secure.

Items that must be installed beforehand: Python, Eclipse Mosquitto MQTT - mosquitto.org, Paho MQTT - pip install paho.mqtt, Websockets - pip install websockets, Download all files.

First open a command prompt and run the generate certs - python generate_client_certs.py. Run the mosquitto MQTT broker - mosquitto -c mosquitto_mtls.conf -v. Run the dashboard subscriber - python subscriber_dashboard.py. Run the publisher - python publisher_defended.py. Finally run the attack simulator that simulates two types of attacks, a replay attack and an injection - python attack_simulator.py.

