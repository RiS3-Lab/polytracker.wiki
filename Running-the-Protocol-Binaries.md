## Protocol Commands

This contains instructions on how to get each of our evaluation target protocols running.

### Mosquitto
```bash
make binary -j
./src/mosquitto
./client/mosquitto_sub -t 'test1/test'
```

### OpenDDS
```bash
./configure
make -j
cd ./DevGuideExamples/DCPS/Messenger
./publisher
./subscriber

# If you want to run pub/sub tests.
./run_test.pl
```

### Wakaama
```bash
mkdir -p build
# Server.
cmake ../examples/server
make -j
./lwm2mserver [Options]

# Client.
cmake ../examples/client
make -j
./lwm2mclient [Options]
```

### DSVPN
```bash
make -j
# Create server-side contents.
dd if=/dev/urandom of=vpn.key count=1 bs=32
base64 < vpn.key
sudo ./dsvpn server vpn.key

# Create client.
echo ohKD...W4= | base64 --decode > vpn.key
sudo ./dsvpn client vpn.key 34.216.127.34
```

### MQTT-C
```bash
make -j
./bin/simple_publisher
./bin/simple_subscriber
```