In a local (home or enterprise) network, service auto-discovery could be implemented with zeroconf. Here we use Avahi/Bonjour. [Reference](https://github.com/mqtt/mqtt.github.io/wiki/broker_auto-discovery)

- Configuration

On a Linux OS with avahi-daemon installed, create a service file under `/etc/avahi/services/` would help publish services right away. An example would look like:

```xml
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
 <name replace-wildcards="yes">Mosquitto MQTT server on %h</name>
  <service>
   <type>_mqtt._tcp</type>
   <port>1883</port>
   <txt-record>a=1</txt-record>
   <txt-record>b=1</txt-record>
   <txt-record>c=1</txt-record>
  </service>
</service-group>
```

While on the client side, a service discovery tool can be used to browse and resolve the service broadcasted on the local network. For python, use [PYPI-zeroconf](https://pypi.python.org/pypi/zeroconf); and for Java, use [jmDNS](https://github.com/jmdns/jmdns); both are applicable on all platforms: OS X, Windows, Linux.

Android/iOS can also use this service.

- Security

If configuration details are needed, encrypted messages can be put in `txt-record` field.
