**Introduction**

This will helps you to how to build the base OS of CBO server using Infra Jenkins pipeline jobs.

**Requirements**

* W2K12-T182 template should be available to run the Infra CBO server build jobs
* Server should be connected to ECP host.
* VM Host policy should be enabled in VMware cluster.
* Server should have DNS entry as xx.xx.0.31.
* Server Object should not present in Active directory (AD).

**Why do we need Infra Pipeline Jobs**

* To create a VM and install the base operating system with latest patches (Windows 2012).
* To Shutdown the running VM.
* To delete the VM along with removing  server entry from AD.

**What you need to know**

* This jobs used in Jenkins011 CBO server build pipeline through API.
* Need access to pvstrop01 Jenkins to run the Infra jobs.

**Infra Jenkins Links**

[Infra Build Job](https://pvstrops01.tgrc.tesco.org/job/CBO%20Server%20Builds/job/CBO%20Server%20MultiStageBuild%20-%20Production/)

[Shutdown Job](https://pvstrops01.tgrc.tesco.org/job/CBO%20Server%20Builds/job/CBO%20Server%20Stop%20VM%20-%20Production/)

[Delete VM Job](https://pvstrops01.tgrc.tesco.org/job/CBO%20Server%20Builds/job/CBO%20Server%20Delete%20-%20Production/)