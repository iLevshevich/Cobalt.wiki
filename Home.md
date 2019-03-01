### Introduction
Once it was necessary to connect my old project to the [RabbitMQ](https://en.wikipedia.org/wiki/RabbitMQ)-based data bus. Instead of including the library for working with the [AMQP](https://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol) protocol, the RabbitMQ <-> TCP adapter was made.

### Installing on Windows (manual)
This guide describes how Cobalt can be installed and configured manually on Windows.

**Download the Cobalt:**

Description |	Download
------------|------------
Binary build for Windows systems (from [GitHub](https://github.com/iLevshevich/Cobalt/releases)) |	[cobalt-windows-x86-1.0.0.1.zip](https://github.com/iLevshevich/Cobalt/releases)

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
`{
    "dispatchers": []
}`

_Dispatchers_:

Parameter |	Description 
------------|------------
id |	Dispatcher GUID
description|	Dispatcher description 
type|	Dispatcher type

* _TcpToTcp_:

Parameter |	SubParameter|	Description 
------------|------------|-------------
input|	host|	Description
input|	port|	Description
output|	host|	Description
output|	port|	Description

* _TcpToAmqp_:
* _AmqpToAmqp_:
* _AmqpToTcp_:







