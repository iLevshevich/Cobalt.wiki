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

Run _Windows PowerShell Integrated Scripting Environment ISE_ as an administrator and register event log: 
> **[System.Diagnostics.EventLog]::CreateEventSource("Cobalt.Service", "Application")**

**Register service:**

Run _command line interpreter_ as an administrator and register service:
> **sc create Cobalt.Service binpath= "%bin_path%\Cobalt.Service.exe -O %settings_path%\settings.conf"**

> _bin_path_ - **C:\Program Files (x86)\Cobalt**. 

> _settings_path_ - **C:\Program Files (x86)\Cobalt\Settings**.
