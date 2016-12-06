## Preparation

- data

    - mongodb (LAN)
    - data fetching (WAN)

        download startup data from remote db:
        ```bash
        mongodump --host localhost --port 27017 --db a --collection b.1 -o backup/ --excludeCollectionsWithPrefix=c --oplog
        mongorestore --host localhost --port 28018 backup/
        ```

        then sync remote data to local db:
        ```bash
        # use mongo-connector to sync data from remote db
        mongo-connector -c mc.json
        ```

        mongo-connector config
        - compile with [latest source](https://github.com/mongodb-labs/mongo-connector) to enable `include`/`exclude`/`mapping` regex feature
        - remote prepending `__` to enable ssl and authentication
        ```json
        {
           "mainAddress": "$remote_host:$remote_port",
           "oplogFile": "/var/log/mongo-connector/oplog.timestamp",
           "verbosity": 2,
           "continueOnError": true,
           "logging": {
             "type": "file",
             "filename": "/var/log/mongo-connector/mongo-connector.log",
             "format": "%(asctime)s [%(levelname)s] %(name)s:%(lineno)d - %(message)s",
             "rotationWhen": "D",
             "rotationBackups": 30
           },
           "namespaces": {
             "include": ["a.b_*", "a_*"]
           },
           "docManagers": [{
             "docManager": "mongo_doc_manager",
             "targetURL": "$local_host:$local_port"
           }],
           "__ssl": {
             "__sslCertfile": "Path to certificate to identify the local connection against MongoDB",
             "__sslKeyfile": "Path to the private key for sslCertfile. Not necessary if already included in sslCertfile.",
             "__sslCACerts": "Path to concatenated set of certificate authority certificates to validate the other side of the connection",
             "__sslCertificatePolicy": "Policy for validating SSL certificates provided from the other end of the connection. Possible values are 'required' (require and validate certificates), 'optional' (validate but don't require a certificate), and 'ignored' (ignore certificates)."
           },
           "__authentication": {
             "__adminUsername": "username",
             "__password": "password",
             "__passwordFile": "mongo-connector.pwd"
           }
        }
        ```

- services

    - mqtt (LAN)
    - socket.io (WAN)

## Deployment

```bash
# packaging: package located in 'target/' directory, $local.jar
mvn clean package

# run
nohup java -jar $local.jar > localserver.log &

# run with properties: listening on port '8888'
nohup java -jar $local.jar --server.port=8888 > localserver.log &
```

### Configurations

configurable via command-line arguments

config key | description
-----------|-------------
mongo.map.host | mongo host for data source
mongo.map.port | mongo port for data source
mongo.map.database | mongo database name for data source
mongo.mqtt.host | mqtt data store host
mongo.mqtt.port | mqtt data store port
mongo.mqtt.database | mqtt data store database name
mqtt.topic.rescue | rescue(mqtt topic shared with AccessPoint(BLE-scan)
mqtt.topic.trace | bracelet trace mqtt topic shared with AccessPoint(BLE-scan)
mqtt.topic.drop | bracelet dropped mqtt topic shared with AccessPoint(BLE-scan)
mqtt.topic.rescue.app | rescue mqtt topic shared with admin APP
mqtt.local.uri | mqtt server uri
socket.io.app.key | remote socket.io `server` role (communication channel with remote server)
socket.io.event.position | remote socket.io `position` topic
socket.io.remote.uri | remote socket.io uri