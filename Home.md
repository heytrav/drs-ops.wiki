# DRS

Domain Registration System

This is a prototype for an API-based domain reseller platform.

### What's it for?

Provide a way to manage domains using tools like `curl`, scripting language like Python or Perl, or just as a backend for a fancy UI written with `<JS framework of choice here>`.

### What should it be able to do?

* Check availability of domains
* Register domains
* Update domains
* Transfer domains from other domain resellers

There are some examples below.

### What will it *not* do?

* It's not a DNS tool. 
  
  Some domain providers may require nameserver information, but that is purely for `whois` display. You will still need to use something like PowerDNS for creating `A` or `CNAME` records.



## Progress so far

* Persistent EPP connection to multiple registries. 
* API functionality
  * Login with authentication token (JWT)
  * Domain availability check
  * Bulk domain availability check 
    * check availability of domain in multiple tld endings at once
  * Create/Update/Delete contact details
    * Includes whois privacy option
  * Update registry contact info
  * Create nameserver object at registries
  * Register domains
  * Update domains
    * Change contacts, nameservers, status

## Overview


![Implementation Overview](https://github.com/heytrav/compose-drs/blob/master/images/domain-reg-diagram-2017-07-04.png)

### Microservices


* [nodepp](https://github.com/heytrav/nodepp) (Node.js)
  * NZRS
  * CentralNic
  * CoCCA
* [Domain Registration API](https://github.com/heytrav/drs-project) (Django)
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

These are the registries that I am currently testing with. They were chosen primarily because I was able to get free access to their _online test environments_ (OTE). I plan to add more in the future if this application does indeed go live.

1. [Council of Country Code Administrators](https://cocca.org.nz/index.html) (CoCCA)
  
   * .cx, .gs, .gy, .ki, .ms, .nf, .sb

2. NZRS

   * .nz, .co.nz, .net.nz, .geek.nz

3. CentralNic

   * .bar, .host, .xyz, .wiki, .website, .college, .ink, .press, .rest, .online, .site, .security, .love


### Examples

>Note: Currently this application only interacts with respective registry OTE.

#### Check availability of domain(s)

Find out whether a domain is free for registration. It is possible to get availability for a specific domain:
```
GET /v1/available/<domain.tld>/
```



![Check Domains](https://github.com/heytrav/compose-drs/blob/master/images/check-domain.gif)
If you leave away the `.tld` the API will respond with availability for all supported endings.

#### Register a domain

Create a specific domain. The simplest way is just to post the domain you want to register:
``` 
POST /v1/domains
  {"domain": "my-domain.tld"}
```

![Register domain](https://github.com/heytrav/compose-drs/blob/master/images/register-domain.gif)


#### Query domain info

Retrieve information about a domain
```
GET /v1/domains/<somedomain.tld>/
```
![Register domain](https://github.com/heytrav/compose-drs/blob/master/images/info-domain.gif)


