# Main Concept.

MyNoSqlServer is a caching concept which makes possible to keep cached data locally at the microservices.

### MyNoSqlServer has 4 main components:
* MyNoSqlServer - Main node which has the ability to keep and update data;
* MyNoSqlServerNode - The read replica, which synchronizes data from the Main node and keeps it at the local data center. (https://github.com/MyJetTools/my-no-sql-node)
* MyNoSqlDataWriter - the client Library, which gives the ability to write data to the main node; (https://github.com/MyJetTools/my-no-sql-data-writer).
* MyNoSqlTcpReader - the client library, which uses TCP/IP Binary protocol to synchronize to the microservice once it Updated in Master Node. (https://github.com/MyJetTools/my-no-sql-tcp-reader)