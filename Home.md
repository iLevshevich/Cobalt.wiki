### Introduction
Once it was necessary to connect my old project to the [RabbitMQ](https://en.wikipedia.org/wiki/RabbitMQ)-based data bus. Instead of including the library for working with the [AMQP](https://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol) protocol, the RabbitMQ <-> TCP adapter was made.

### Installing on Windows (manual)
This guide describes how Cobalt can be installed and configured manually on Windows.

**Download the Cobalt:**

Description |	Download
------------|------------
Binary build for Windows systems (from [GitHub](https://github.com/iLevshevich/Cobalt/releases)) |	[cobalt-windows-x86-1.0.0.1.zip](https://github.com/iLevshevich/Cobalt/releases/download/v1.0.0.1/cobalt-windows-x86-1.0.0.1.zip)

**Install Service:**

From the zip file, extract the folder named Cobalt into **C:\Program Files (x86)\Cobalt** (or somewhere suitable for application files). 

_Folder structure_:
* _Cobalt_:
  * _Service_:
    * _Logs_: 
    * _Settings_:
      * settings.conf   
      * dispatchers.conf
    * Cobalt.AMQP.dll
    * Cobalt.Manager.dll
    * Cobalt.Service.exe
    * Cobalt.TCP.dll
    * PocoFoundation.dll
    * PocoNet.dll
  * _UI_:
    * Properties:
      * cobalt.properties
      * cobalt.security.xml
    * Cobalt.UI-0.0.1.jar

**Register event log:**

Run _Windows PowerShell Integrated Scripting Environment_ as an administrator and register event log: 

> [System.Diagnostics.EventLog]::CreateEventSource("Cobalt.Service", "Application")

**Register service:**

Run _command line interpreter_ as an administrator and register service:

> sc create Cobalt.Service binpath= "%bin_path%\Cobalt.Service.exe -O %settings_path%\settings.conf"

Parameter |	Value
------------|------------
bin_path |	**C:\Program Files (x86)\Cobalt**\Service 
settings_path |	**C:\Program Files (x86)\Cobalt**\Service\Settings

**Configure service:**

_settings.conf_: 
* [_dll_]
  * _amqp-path_=**C:\Program Files (x86)\Cobalt**\Service\Cobalt.AMQP.dll
  * _tcp-path_=**C:\Program Files (x86)\Cobalt**\Service\Cobalt.TCP.dll
  * _manager-path_=**C:\Program Files (x86)\Cobalt**\Service\Cobalt.Manager.dll
* [_log_]
  * _file-path_=**C:\Program Files (x86)\Cobalt**\Service\Logs\Cobalt.Manager.%d-%m-%Y_%N.log
* [_dispatchers_]
  * _file-path_=**C:\Program Files (x86)\Cobalt**\Service\Settings\dispatchers.conf
* [_security_]
  * _white-list_=0696E0B5-BF92-4FDC-94E0-C534EF0A2F23

Parameter |	Description |	Default value
------------|------------|--------------
dll.amqp-path |	Path to Cobalt.AMQP.dll|	- 
dll.tcp-path |	Path to Cobalt.TCP.dll|	-
dll.manager-path |	Path to Cobalt.Manager.dll|	- 
log.file-path |	Path to log file|	-
log.max-files |	Maximum log files in the folder|	10 
log.rotation-size |	Log file rotation size|	10 * 1024 * 1024
log.min-free-space |	Minimum free space in the folder|	100 * 1024 * 1024
dispatchers.file-path |	Path to dispatchers.conf|	-
management.server-port |	Management server port|	15000
security.white-list |	list of clients GUIDs|	-

_dispatchers.conf_:
* Minimal config:  
```
{  
    "dispatchers": []  
}
```

_Dispatchers_:

Parameter |	Description 
------------|------------
id |	Dispatcher GUID
description|	Dispatcher description 
type|	Dispatcher type

* _TcpToTcp_:

Parameter |	SubParameter|	Description 
------------|------------|-------------
input|	host|	Server host (IPv4)
input|	port|	Server port
output|	host|	Client host (IPv4)
output|	port|	Client port

For example:
```
{
  "id": "4C72D080-F0AA-41F2-B9A6-6C4315F40EB3",
  "description": "15201 -> 15101",
  "type": "TcpToTcp",
  "input": {
    "host": "127.0.0.1",
    "port": "15201"
  },
  "output": {
    "host": "127.0.0.1",
    "port": "15101"
  }
}
```

* _TcpToAmqp_:

Parameter |	SubParameter|	Description 
------------|------------|-------------
input|	host|	Server host (IPv4)
input|	port|	Server port
output|	host|	RabbitMQ host (IPv4)
output|	port|	RabbitMQ port
output|	user|	RabbitMQ user name (user must have administrator privileges for virtual host)
output|	password|	RabbitMQ password
output|	vhost|	RabbitMQ virtual host
output|	prefetch|	RabbitMQ prefetch
output|	exchange|	RabbitMQ exchange
output|	queue|	RabbitMQ queue
output|	routing_key|	RabbitMQ routing key

For example:
```
{
  "id": "54D8E2BB-F0D8-4A96-A149-CFB19EFF6C3C",
  "description": "15102 -> queue(test)",
  "type": "TcpToAmqp",
  "input": {
    "host": "127.0.0.1",
    "port": "15102"
  },
  "output": {
    "host": "10.10.10.10",
    "port": "5672",
    "user": "test_admin",
    "password": "test_password",
    "vhost": "\/test",
    "prefetch": "1000",
    "exchange": "exchange",
    "queue": "queue",
    "routing_key": "test"
  }
}
```

* _AmqpToAmqp_:

Parameter |	SubParameter|	Description 
------------|------------|-------------
input|	host|	RabbitMQ host (IPv4)
input|	port|	RabbitMQ port
input|	user|	RabbitMQ user name (user must have administrator privileges for virtual host)
input|	password|	RabbitMQ password
input|	vhost|	RabbitMQ virtual host
input|	prefetch|	RabbitMQ prefetch
input|	exchange|	RabbitMQ exchange
input|	queue|	RabbitMQ queue
input|	routing_key|	RabbitMQ routing key
output|	host|	RabbitMQ host (IPv4)
output|	port|	RabbitMQ port
output|	user|	RabbitMQ user name (user must have administrator privileges for virtual host)
output|	password|	RabbitMQ password
output|	vhost|	RabbitMQ virtual host
output|	prefetch|	RabbitMQ prefetch
output|	exchange|	RabbitMQ exchange
output|	queue|	RabbitMQ queue
output|	routing_key|	RabbitMQ routing key

For example:
```
{
  "id": "768E803E-8DB5-4A05-A31E-5DCE06837F8E",
  "description": "queue(test) -> queue1(test1)",
  "type": "AmqpToAmqp",
  "input": {
    "host": "10.10.10.10",
    "port": "5672",
    "user": "test_admin",
    "password": "test_password",
    "vhost": "\/test",
    "prefetch": "1000",
    "exchange": "exchange",
    "queue": "queue",
    "routing_key": "test"
  },
  "output": {
    "host": "10.10.10.10",
    "port": "5672",
    "user": "test_admin",
    "password": "test_password",
    "vhost": "\/test",
    "prefetch": "1000",
    "exchange": "exchange",
    "queue": "queue1",
    "routing_key": "test1"
  }
}, 
```

* _AmqpToTcp_:

Parameter |	SubParameter|	Description 
------------|------------|-------------
input|	host|	RabbitMQ host (IPv4)
input|	port|	RabbitMQ port
input|	user|	RabbitMQ user name (user must have administrator privileges for virtual host)
input|	password|	RabbitMQ password
input|	vhost|	RabbitMQ virtual host
input|	prefetch|	RabbitMQ prefetch
input|	exchange|	RabbitMQ exchange
input|	queue|	RabbitMQ queue
input|	routing_key|	RabbitMQ routing key
output|	host|	Server host (IPv4)
output|	port|	Server port

For example:
```
{
  "id": "2F4050C8-F839-4A18-BA3D-993500E43FC8",
  "description": "queue1(test1) -> 15205",
  "type": "AmqpToTcp",
  "input": {
    "host": "10.10.10.10",
    "port": "5672",
    "user": "test_admin",
    "password": "test_password",
    "vhost": "\/test",
    "prefetch": "1000",
    "exchange": "exchange",
    "queue": "queue1",
    "routing_key": "test1"
  },
  "output": {
    "host": "127.0.0.1",
    "port": "15205"
  }
}
```
**Run service**:

Run _command line interpreter_ as an administrator and run service:

> net start Cobalt.Service


**Install UI:**

[**Install Java 1.8**](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)

**Configure UI server:**

_cobalt.properties_:

Parameter |	Description |	Default value
------------|------------|--------------
cobalt.server.port |	UI Server port|	80 
cobalt.client.host |	Cobalt.Service host|	localhost 
cobalt.client.port |	Cobalt.Service port|	15000
cobalt.client.id |	Client GUID|	- 

_cobalt.security.xml_:

* Set username and password
* Set grants to operations

**Run UI server**:

Run _command line interpreter_ as an administrator and run UI server:

> java -Xms1024m -Xmx1024m -XX:+UseG1GC -server -Dcobalt.security.location=%properties_path%\cobalt.security.xml -Dcobalt.properties.location=file:%properties_path%\cobalt.properties -jar %bin_path %\Cobalt.UI-0.0.1.jar

Parameter |	Value
------------|------------
bin_path |	**C:\Program Files (x86)\Cobalt**\UI
properties_path |	**C:\Program Files (x86)\Cobalt**\UI\Properties

**Open browsers**:

* Microsoft Edge (>= IE10)
* Mozilla Firefox
* Google Chrome

> **Link**: http://localhost (Ip/domain name UI server):80 (port UI server)
