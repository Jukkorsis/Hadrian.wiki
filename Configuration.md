**host.detailsUrl**
* Hadrian uses this url to request secondary details about a host. For more information see [Secondary Host Details](Secondary-Host-Details)

**logback.filename**
* Default: logback.xml
    
**jetty.port**
* Default: 9090

**jetty.idleTimeout**
* Default: 1000

**jetty.idleTimeout**
* Default: 100

**webhook.callbackHost**
* Default: 127.0.0.1

**webhook.serviceUrl**
* Default: 127.0.0.1:9090/webhook/service

**webhook.hostUrl**
* Default: 127.0.0.1:9090/webhook/host

**webhook.vipUrl**
* Default: 127.0.0.1:9090/webhook/vip

**webhook.hostVipUrl**
* Default: 127.0.0.1:9090/webhook/hostvip

**maven.url**
* Default: 127.0.0.1/mvnrepo/internal/

**maven.username**
* Default: -

**maven.password**
* Default: -

**maven.maxVersions**
* Default: 15

**maven.factoryClassName**
* Default: com.northernwall.hadrian.maven.HttpMavenHelperFactory
* Alternative: com.northernwall.hadrian.maven.SshMavenHelperFactory

**dataAccess.factoryClassName**
* Default: com.northernwall.hadrian.db.InMemoryDataAccessFactory
* Alternative: com.northernwall.hadrian.db.CassandraDataAccessFactory

**access.factoryClassName**
* Default: com.northernwall.hadrian.access.SimpleAccessFactory

**cassandra.node**
* Default: 127.0.0.1

**cassandra.keyspace**
* Default: devops

**cassandra.replicationFactor**
* Default: 1

**inMemory.dataFileName**
* Default: data.json

**config.dataCenters**
* Default: dc

**config.networks**
* Default: prd, tst

**config.envs**
* Default: Java7, Java8, NodeJS

**config.sizes**
* Default: S, M, L, XL

**config.protocols**
* Default: HTTP, HTTPS, TCP

**config.domains**
* Default: northernwall.com";
 