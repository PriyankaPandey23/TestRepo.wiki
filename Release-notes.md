# RAF 3.7.0-EA Release Notes

Release Date: 20190713


# 1. Overview

## Changes

*     CDAP compatibility with Spark 2.3
*     CDAP compatibility with HDP 3.1
      a.    Compatibility with HBASE 2.0
      b.    Compatibility with HIVE 3.1
      c.    Support of runtime impersonation
*     CDAP accelerators support for
      a.    Kafka plugin compatibility with Kafka 2.0, secured with Kerberos
      b.    For ES plugins, all elasticsearch client library versions are now upgraded to 7.1.1. 

      The plugin compatibility has been tested with      
        1) Elasticsearch cluster version 7.1.1
        2) Elasticsearch cluster version 6.2.2, secured with LDAP


# 2. Component List

## HortonWorks HDP Platform

| Component     | Version.      |
| ------------- | ------------- |
| CDAP          | 5.1.205       |


## Container Framework

| Component     | Version.      |
| ------------- | ------------- |
| Kubernetes    | 1.10.2        |
| Docker CE     | 17.03.2       |
 

## Others

| Component     | Version.      |
| ------------- | ------------- |
| OpenJDK       | 1.8.0.131     |
| HAProxy       | 1.5          |

# 3. Known Issues

* On HDP 3.1 cdap cli not working. (RAFD-1509)
* Hive source and sink plugin are not working. (RAFD-1513)

# 4. Artifact and Documents List

| Artifact.     | Location.     | Description   |
| ------------- | ------------- | ------------  |  
| tar           | /data/raf/3.7.0-EA/cdap.tar  |
| RAF Installation Guide | /data/raf/3.7.0-EA/docs/RAF-Installation-Guide.pdf  | Install guide |
| RAF Accelerator Guide  | /data/raf/3.7.0-EA/docs/RAF-Accelerators-Reference-Guide.pdf  | Accelerator Ref guide |
| RAF O&T Guide | /data/raf/3.7.0-EA/docs/RAF-O&T-Guide.pdf  | O&T guide |
| RAF Release Notes | /data/raf/3.7.0-EA/docs/release-notes.md  | Release Notes |


***
