# DRS

Domain Registration System

## Overview


![Implementation Overview](https://github.com/heytrav/compose-drs/blob/master/images/drs-implementation-2017-06-07.png)

### Microservices

* nodepp
  * NZRS
    .nz, .co.nz, .net.nz, .geek.nz
  * CentralNic
    .bar, .host, .xyz, .wiki, .website, .college, .ink, .press, .rest
  * CoCCA
    .cx, .gs, .gy, .ki, .ms, .nf, .sb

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

## API





## References

1. [Council of Country Code Administrators](https://cocca.org.nz/index.html) (CoCCA)