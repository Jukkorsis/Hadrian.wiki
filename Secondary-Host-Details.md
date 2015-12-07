The details shown about a host come from either Hadrian's inventory or from a secondary source.

To collect secondary details about a host, Hadrian called the URL defined by the config parameter 'host.detailsUrl'. Hadrian replaces any instance of '{host}' with the name of the host.

The response of the 'GET' request needs to be a JSON array of objects that consist of two attributes; 'label' and 'value'.  For example:

`[
{label: "OS", value: "CentOS 5"},
{label: "Up Time", value: "1 days 3 hours"},
{label: "Rack", value: "3"}
]`