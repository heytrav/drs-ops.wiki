# DRS

Domain Registration System

This is a prototype for an API-based domain reseller platform.

## Progress so far
* Persistent EPP connection to multiple registries. 
* API functionality
  * Login with authentication token (JWT)
  * Domain availability check
  * Bulk domain availability check 
    >check availability of domain in multiple tld endings at once
  * Create/Update/Delete contact details
  * Update registry contact info
  * Create nameserver object at registries
    >Note: this is not the same as DNS
  * Register a domain
  * Update domain 
    >Change contacts, nameservers, status

## Overview


![Implementation Overview](https://github.com/heytrav/compose-drs/blob/master/images/domain-reg-diagram-2017-06-28.png)

### Microservices


* [nodepp](https://github.com/heytrav/nodepp)
  * NZRS
  * CentralNic
  * CoCCA
* [Domain Registration API](https://github.com/heytrav/drs-project)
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


### Operations

| Object Type | Contact  | Domain  | Nameserver |
|-------------|----------|---------|------|
| availability check   |      |  ✅      |
| info  |    ✅     | ✅      | ✅     |
|  create     | ✅       |     ✅      |  ✅    |
| update   | ✅     | ✅     |  | 
| delete   |     |     |     | 
| renew   |    |    |    | 
| transfer   |     |      |     | 


## Still TODO

See [project backlog](https://github.com/heytrav/compose-drs/projects/1)


## Registries

1. [Council of Country Code Administrators](https://cocca.org.nz/index.html) (CoCCA)
  
   * .cx, .gs, .gy, .ki, .ms, .nf, .sb

2. NZRS

   * .nz, .co.nz, .net.nz, .geek.nz

3. CentralNic

   * .bar, .host, .xyz, .wiki, .website, .college, .ink, .press, .rest