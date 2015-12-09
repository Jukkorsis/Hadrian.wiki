Hadrian is an inventory management system, by itself Hadrian is unable to create, update, or decommission hosts or anything else. When operations are performed, Hadrian makes HTTP POST calls to execute those requests, these calls are called web hooks. The execution of an operation may take some time, because of this web hook requests return immediately, then when the operation is completed an HTTP POST callback is made.

There are four web hook URLs that need to be configured, each for a different type of entity:

1. Service
1. Host
1. VIP
1. Host VIP

The body of the POST call is as follows, with attributes newService, host, newHost, vip, and newVip populated only when required.

    {
    id: "###",
    type: "service | host | vip | hostvip",
    operation: "create | update | delete",
    nextId: "###",
    callbackUrl: "http://----",
    username: "----",
    fullname: "----",
    requestDate: "----",
    service: { },
    newService: { },
    host: { },
    newHost: { },
    vip: { },
    newVip: { }
    }

The attributes service and newService have the following structure.

    {
    serviceId: "----",
    serviceAbbr: "----",
    serviceName: "----",
    teamId: "----",
    runAs: "----",
    gitPath: "----",
    mavenGroupId: "----",
    mavenArtifactId: "----",
    versionUrl: "----",
    availabilityUrl: "----",
    startCmdLine: "----",
    stopCmdLine: "----"
    }

The attributes host and newHost have the following structure.

    {
    hostId: "----",
    hostName: "----",
    dataCenter: "----",
    network: "----",
    env: "----",
    size: "----",
    version: "----"
    }

The attributes vip and newVip have the following structure.

    {
    vipId: "----",
    vipName: "----",
    dns: "----",
    domain: "----",
    external: "----",
    network: "----",
    protocol: "----",
    vipPort: "----",
    servicePort: "----"
    }