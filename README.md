IoT Water Sensor Security Dashboard

A secure MQTT pipeline for IoT water sensor telemetry, built to demonstrate how mutual TLS (mTLS) and application-level validation defend against common IoT attack patterns — replay attacks and message injection.

Built by Scotty Shouldice during an externship with Hydroficient, where I learned the process of taking an insecure sensor pipeline and hardening it end to end: broker-level authentication, encrypted transport, per-client certificates, and defended message handling.

Why this exists

Most IoT demos publish sensor data over plaintext MQTT with no authentication — anyone on the network can read every message, and anyone can publish a fake one. This project starts from that baseline and adds the layers a production deployment actually needs:

Mutual TLS (mTLS) so the broker and every client authenticate each other with certificates, not just a username and password
A dashboard subscriber that only trusts messages from clients holding a valid, broker-issued certificate
A defended publisher that validates and signs its own telemetry before it goes on the wire
An attack simulator that actively tries a replay attack and an injection attack against the running system, so the defenses aren't just theoretical — you can watch them hold or fail in real time

Every component connects to the broker over TLS using a certificate issued by generate_client_certs.py. The broker will not accept a connection from a client that can't present a valid cert, and the subscriber applies its own checks on top of that before treating a message as trustworthy sensor data.
Prerequisites
Python 3.8+
Eclipse Mosquitto — the MQTT broker. Install it and make sure the mosquitto command is on your PATH.
Paho MQTT — the Python MQTT client library
websockets — for the dashboard's live updates

Install the Python dependencies:

bash
pip install paho-mqtt websockets

Consider adding a requirements.txt with paho-mqtt and websockets pinned to the versions you tested against, so pip install -r requirements.txt works instead of listing packages by hand.

Setup and usage

Clone or download this repository, then open five terminal windows (or tabs) in the project directory — each component runs continuously and needs its own terminal.

1. Generate certificates
bash
python generate_client_certs.py

This creates the certificate authority (CA) and per-client certificates that the broker and every Python component use to authenticate each other over TLS. Run this once before the first launch, and again if you ever need to rotate credentials.

2. Start the MQTT broker
bash
mosquitto -c mosquitto_mtls.conf -v

Starts Mosquitto with the mTLS configuration, listening on the port defined in mosquitto_mtls.conf (typically 8883). The -v flag prints verbose logs, so you can watch connections — and rejected connection attempts — as they happen. Leave this running.

3. Start the dashboard subscriber
bash
python subscriber_dashboard.py

Connects to the broker, subscribes to the sensor topics, and displays incoming readings. This is your live view into what the system is receiving — legitimate data, and later, the attack traffic.

4. Start the publisher
bash
python publisher_defended.py

Publishes simulated water sensor telemetry (flow rate, pressure, water level — whichever your sensors model) as authenticated, validated MQTT messages. This is the "legitimate traffic" baseline the dashboard should be showing.

5. Run the attack simulator
bash
python attack_simulator.py

With everything else running, this launches two attacks against the live system:

Replay attack — captures and re-sends a previously published message
Injection attack — attempts to publish a fabricated or malformed message

Watch the dashboard and the broker logs while this runs. A successful defense means the dashboard either rejects or clearly flags the attack traffic instead of displaying it as legitimate data — take a screenshot of this for your portfolio.

Suggested run order for a demo
Start the broker (step 2) and let it settle.
Start the dashboard (step 3) so you have a place to watch results.
Start the publisher (step 4) and confirm normal readings appear.
Run the attack simulator (step 5) and narrate what the dashboard does with each attack.

Security notes
Never commit the certs/ directory. Generated certificates and private keys should stay out of version control; add certs/ to .gitignore and commit only generate_client_certs.py, which regenerates them locally.
This project is a learning and demonstration environment. Before treating this pattern as production-ready, add certificate revocation handling, broker-side access control lists (ACLs) per topic, and a real persistence layer for dashboard state.
Acknowledgments

Built during an externship with Hydroficient, focused on securing IoT telemetry pipelines for water sensor networks.
