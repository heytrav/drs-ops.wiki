# DRS

Domain Registration System

## Overview


![Implementation Overview](https://github.com/heytrav/compose-drs/blob/master/images/drs-implementation-2017-06-07.png)

### Microservices


* nodepp
  * NZRS
  * CentralNic
  * CoCCA
* API (Django Rest Framework)
* Celery (Django)
* RabbitMQ
* Memcached
* Nginx
* DB (mysql)

### Stack

* 4 VMs in Catalyst Cloud
* Docker Swarm

## API

[API Schema](https://150.242.40.210/schema/#/)



### EPP integration

| Object Type | Contact  | Domain  | Host |
|-------------|----------|---------|------|
| check   |      |  ✅      |
| info  |    ✅     | ✅      | ✅     |
|  create     | ✅       |     ✅      |  ✅    |
| update   | ✅     | ✅     |  | 
| delete   |     |     |     | 
| renew   |    |    |    | 
| transfer   |     |      |     | 


## Registries

1. [Council of Country Code Administrators](https://cocca.org.nz/index.html) (CoCCA)
  
   * .cx, .gs, .gy, .ki, .ms, .nf, .sb

2. NZRS

   * .nz, .co.nz, .net.nz, .geek.nz

3. CentralNic

   * .bar, .host, .xyz, .wiki, .website, .college, .ink, .press, .rest