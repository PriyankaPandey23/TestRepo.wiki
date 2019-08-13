# RAF 3.7.1 Release Notes

Release Date: 20190813


## 1. Changes

* RAF Visualization Framework container for  Diane (UIC-1759)
* Single Sign On support for RVF (UIC-1783)
* Dashboard Builder WalkMe support (UIC-1765)
* Performance Improvement of RVF using caching layer (UIC-1758)
* Production IDE installation pre-requisite for JIO on HDP 3.1 
* Production IDE enablement with RAF Designer suite
* Continuous Learning Accelerator to be made available in raf-community-plugins with both binary and multiclass classification support
* Supporting all cdap-plugins core accelerators on secured HDP 3.1 with Spark 2.3.2
* Fixing defects for Hive Issues
* Simplify Notebook and Playbook users to publish their work (models) to Model Repository for review/collaboration/usage
* Resolve TDF Security Vulnerabilities raised by TDF team during penetration tests
* Model Deployment as MicroService
* Provide Auto Feature recommendation on given dataset for a given target variable
* EDA Service in RAF
* Fixing defects in AFE and MRDS services
* Fixing TDF Security Vulnerabilities raised by TDF team during penetration tests.
* Model Deployment as MicroService



  


##  2. Component List


| Component     | Version     |
| ------------- | ------------- |
| HDP          | 3.1.0       |
| BPL|[6.1.0](https://github.com/Guavus/base-platform-provisioner/wiki/Release-Notes/bf124565c5c16c7297310594e8db972599fd5d3e)|




## 3. Known Issues

*    RAFD-1722 - CDAP -> KNOX -> Getting timeout exception randomly on cdap UI
*    RAFD-1723 - CDAP -> knox -> on UI randomly getting 401 exception, then we need to restart knox to remove exception
*    RAFD-1725 - CDAP - KNOX -> UI is very slow 
*    RAFD-1561 - CDAP HDP 3.1 : ADLS wrangler not working for using jceks option 
*    RAFD-1629 - On CDAP UI, record count for hive source plugin showing incorrect 
*    RAFD-1608 - On schedule the pipeline, getting error like "co.cask.cdap.common.ServiceUnavailableException" and pipeline failed in 3 secs
*    UIC-1921 - RVF: Not able to save annotation layer in line chart if WALKME option is enabled and placed at bottom 
*    RP-2966 - ToGraph plugin skips all the Edge vertex relation vertex properties if vertex properties of an edge vertex relation is not given in multiple relation. 
*    RP-2965 - ToGraph plugin deployed successfully without vertex properties even through it is required.
*    UIC-1756 - Custom SQL in Metrics field of Line Chart is not working with Hive Table 
*    RAF-330 - AFE installation fails while running ansible script
*    RAF-630 - [AFE][Backend] User is unable to write the data into the hive database using the feature selection 
*    RAF-1055 - Feature Extraction pipeline is not running on HDP 3.1 

  



##  4. Artifact and Documents List

| Artifact     | Description   |
| ------------- | ------------  | 
|raf-provisioner|/data/raf/3.7.1/release|
|cdap-build|/data/raf/cdap-build/5.1.206/release|
|cdap-plugins-enterprise|/data/raf/cdap-plugins-enterprise/6.0.0_2.10.4/release|
| cdap-raf-community-plugins|/data/raf/cdap-raf-community-plugins/6.0.0_2.10.4/release|
| docs  | /data/raf/3.7.1/docs |
| docker   | /data/raf/3.7.1/docker|
|tar|/data/raf/3.7.1/tars|



 


***
