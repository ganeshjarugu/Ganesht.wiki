**Introduction**

* This is the documentation on the ISS infra pipeline job overview and it utilizes the DevOps tools like Jenkins, Chef and GitHub

**Why we need ISS Pipeline Jobs**

* To build the CBO store server (W2012) using Infra and ISS pipeline jobs through chef cookbooks.

**What you need to know**

ISS pipeline has below stages :

* **_Infra Build_** : Triggers the Infra build Job on PVSTROPS Jenkins.

* **_Infra status_** : Getting build status of server from PVSTROPS for every 5 mins.

* **_Chef_Readiness_** : Checks the content of the flag file for verification and uninstalls the existing chef client.

* **_Set_chef_Environment_** : Custom environment file is uploaded to chef server if it is not there. Display the contents of environment file.

* _**Chef_Bootstrap**_ : Copy the chef-client.msi to the server and Bootstrap the Node.

 * _**App_Build:**_  Trigger chef run on the server to install applications.

* _**App_Status:**_  Check the build registry values for every 5min’s and display the status. If chef run fails, then display the failed.flag file

* _**InSpec:**_ Clone the latest cookbooks from the GitHub

* **_Copy_Jenkins_agent:_**  Create slave node, JNLP, Secret Key and Agent copy on ISS01, ISS02, ISS03 and INF02.

* **_Completion:_**  Disable chef client and pos_srv_manager services.

**Implementation**

* Update  the CSV on [Github](https://github.dev.global.tesco.org/InStoreServer/ISS_DevOps/blob/master/ISS_Build/W2012/Build_Pipeline/BuildPipeline.csv) with server details which need to be built.
* Start the build on jenkins using [Trigger Build Job](https://jenkins011.global.tesco.org/jenkins/job/ISS_Build/job/W2012/job/Build_Pipeline/job/Trigger_E2E_ISS_Build_Pipeline_2012/)
* Once triggers it will start the build using [E2E ISS Build pipeline](https://jenkins011.global.tesco.org/jenkins/job/ISS_Build/job/W2012/job/Build_Pipeline/job/E2E_ISS_Build_Pipeline_2012/)

