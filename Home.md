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
bin_path |	C:\Program Files (x86)\Cobalt 
settings_path |	C:\Program Files (x86)\Cobalt\Settings

**Configure service:**

_settings.conf_: 
* [_dll_]
  * _amqp-path_=**C:\Program Files (x86)\Cobalt**\Cobalt.AMQP.dll
  * _tcp-path_=**C:\Program Files (x86)\Cobalt**\Cobalt.TCP.dll
  * _manager-path_=**C:\Program Files (x86)\Cobalt**\Cobalt.Manager.dll
* [_log_]
  * _file-path_=**C:\Program Files (x86)\Cobalt**_\Logs_\Cobalt.Manager.%d-%m-%Y_%N.log
* [_dispatchers_]
  * _file-path_=**C:\Program Files (x86)\Cobalt**_\Settings_\dispatchers.conf
* [_security_]
  * _white-list_=0696E0B5-BF92-4FDC-94E0-C534EF0A2F23

Parameter |	Description |	Default value
------------|------------|--------------
dll.amqp-path |	|	- 
dll.tcp-path |	|	-
dll.manager-path |	|	- 
log.file-path |	|	-
log.max-files |	|	10 
log.rotation-size |	|	10 * 1024 * 1024
log.min-free-space |	|	100 * 1024 * 1024
dispatchers.file-path |	|	-
management.server-port |	|	15000
security.white-list |	|	-



