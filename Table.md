### Use of PVISSAPP server

All the PVISS app servers working as a Node(Agent) for build the ISS server. Workspace has been created on the PVISS server when Jenkins job ran first time.
Path for Workspace in PVISS server - C:\JenkinsWS011\workspace\

### PVISSAPP Server Details

1. PVISSAPP00001UK.global.tesco.org

1. PVISSAPP00002UK.global.tesco.org

1. PVISSAPP00003UK.global.tesco.org

1. PVISSAPP00004UK.global.tesco.org

1. PVISSAPP00005UK.global.tesco.org

1. PVISSAPP00006UK.global.tesco.org

1. PVISSAPP00007UK.global.tesco.org

### How to get access to PVISSAPP servers

For PVISSAPP server access we have to raise access manager request for the below groups and *Roberts,Craig* will be the approver.

* GG-UK-TescoGlobal-InstoreMigration Server services Line1

* GG-UK-TescoGlobal-InstoreMigration Server services Line2

###  Applications installed on PVISSAPP servers

Below are the applications configured in PVISSAPP servers via CHEF and refer the installation document [link](https://github.dev.global.tesco.org/InStoreServer/ISS_DevOps/blob/master/Flowcharts/PVISSAPP%20Servers%20installing%20apps%20via%20chef%20.docx).

| Application Name | Path | 
| --- | :-- | 
| GIT | C:\Program Files |
| Google Chrome | C:\Program Files (x86) |
| CHEF DK | C:\ | 
| Notepad++ | C:\Program Files | 
| JRE_1.8 | C:\Program Files | 

### Build of PVISSAPP servers

The building of PVISAPP servers will be done by raising a request to server team with all required details.

Refer the sample Build Template [Link](https://github.dev.global.tesco.org/InStoreServer/ISS_DevOps/blob/master/Flowcharts/PVISSAPP%20Servers-%20New%20Build%20Sheet%20Template.xlsx).

### Configuration of PVISSAPP server as Jenkins node

[Link](https://github.dev.global.tesco.org/InStoreServer/ISS_DevOps/blob/master/Flowcharts/Configuring%20PVISSAPP%20server%20as%20Jenkins%20slave.docx) for the document of PVISSAPP server configuration as a Jenkins node.


