## Preparation

- data

    - mongodb

      start mongodb in replication mode such that we can use [mongo-connector](https://github.com/mongodb-labs/mongo-connector) to sync data: 
      
      ```bash
      mongod -c mongod.conf --replSet '$cluster_name'`
      mongo
      > rs.initiate()
      ```
      
- services

    - socket.io [WAN/LAN]

## Deployment

```bash
# packaging: package located in 'target/' directory, $remote.jar
mvn clean package

# run
nohup java -jar $remote.jar > remoteserver.log &

# run with properties: listening on port '8888'
nohup java -jar $remote.jar --server.port=8888 > remoteserver.log &
```

### Configurations

config key | description
-----------|-------------
spring.data.mongodb.host | data source host
spring.data.mongodb.port | data source port
spring.data.mongodb.database | database name
distance.coords.euclidean | use 2D-euclidean distance (else use sphere distance)
socket.io.server.uri | socket.io server for `remote/local` server
socket.io.server.key | socket.io `server` role (communication channel with remote server)
socket.io.server.event.position | socket.io position topic
socket.io.app.uri | socket.io server for `server/app` server
socket.io.app.key | socket.io `app` role (communication channel with app)
socket.io.app.event.sub | socket.io app subscription event
socket.io.app.event.unsub | socket.io app unsubscription event
socket.io.app.event.position | socket.io app real-time position event