The details shown about a host come from either Hadrian's inventory or from a secondary source. 

To collect secondary details about a host, Hadrian can call a URL defined by the config parameter 'host.detailsUrl'. Hadrian replaces any instance of '{host}' with the name of the host.  For example...

host.detailsUrl -> http://tools.mydomain.com/host/details?host={host}

host name -> dc-prd-devops-001

url -> http://tools.mydomain.com/host/details?host=dc-prd-devops-001

The response of the 'GET' request needs to be a JSON object. The attributes of the JSON object must be either a String or an array of Strings.  For example:

    {
    OS: "CentOS 5",
    Up_Time: "1 days 3 hours",
    Rack: "3",
    ips: ["127.0.0.1", "10.0.1.1"]
    }