Release Date: September 13th, 2019


## 1. Changes
* Integration of New RAF/BPL provisioner
* Run all RAF services on HDP 3.1 including ES 7.1.1 Support
* CDAP perimeter-security and Single sign on support for CDAP/MetaService using knox
* Vulnerability Fixes in CDAP
* Stability fixes




##  2. Component List


| Component     | Version     |
| ------------- | ------------- |
| HDP          | 3.1.0       |
| BPL|[6.1.1](https://github.com/Guavus/base-platform-provisioner/wiki/Release-Notes/0f4dbafbff567cb49184f6a936a1b59d8de8f0b1)|






## 3. Known Issues

* CDAP real-time pipeline executor instances configuration is ignored (RAFD-1939)
* Back Navigation after seeing details of entity gives error "Page not found" (RAFD-1912)
* REST API requests going to 10443 when CDAP over knox from outside/internal httpcalls (RAFD-1910)
* Unable to create the reports from the report tab. (RAFD-1902)
* Logo not shown while opening CDAP (RAFD-1899)
* 9443 is still exposed for CDAP UI and broken UI visible to user - security issue (RAFD-1890)
* [knox integration] user session logout action is not working on CDAP  (RAFD-1888)
* Log counters for error/warning is not updating on UI (RAFD-1882)
* Any entity delete from the CDAP is not removing the entry from the ATLAS (RAFD-1850)
* Pipeline having hive dataset have application ID as null (RAFD-1767)
* CDAP UI shows loading infinitely after going to Namespaces from below mentioned access point (RAFD-1914)
* Unable to remove starred namespace on CDAP (RAFD-1894)
* Installer:  Cluster node names present inside "/etc/base-platform-provisioner/templates/raf-data-proc-fwk" does not indicate the correct information about servers where cdap has to be installed (RAFD-1867)
* Unable to open cdap namespace after soak run for few days (RAFD-793)
* [VULNERABILITIES] :- Login Page Misconfiguration (RAFD-1716)
* [Vulnerability-XSS Attack]: Save button is not getting disabled if we try to inject javascript code while entering runtime arguments for already deployed pipeline (RAF-1191)
*[Vulnerability-XSS Attack]: Save button is not getting disabled if we try to inject javascript code while configuring already deployed pipeline (RAF-1190)
* [Janusgraph] Stats indicating records processed and dropped with reason should come in cdap as well as in yarn logs (RP-1189)
* [JanusGraph] Not able to process records more than 1000k (RP-1241)
* Installation guide provisioning improvements (RAFR-159)

  




##  4. Artifact and Document List


| Artifact     | Description   |
| ------------- | ------------  | 
|raf-provisioner|/data/raf/3.7.2/release|
|cdap-build|/data/raf/cdap-build/5.1.206/release|
|cdap-plugins-enterprise|/data/raf/cdap-plugins-enterprise/6.0.0_2.10.6/release|
|cdap-raf-community-plugins|/data/raf/cdap-raf-community-plugins/6.0.0_2.10.6/release|
| docs  | /data/raf/3.7.2/docs |
| docker   | /data/raf/3.7.2/docker|
|tar|/data/raf/3.7.2/tars|


