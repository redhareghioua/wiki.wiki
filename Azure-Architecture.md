# Services that can be deployed into a virtual network

Category | Service | Dedicated1 Subnet
-- | -- | --
Compute | Virtual machines: Linux or WindowsVirtual machine scale setsCloud Service: Virtual network (classic) onlyAzure Batch | NoNoNoNo2
Network | Application Gateway - WAFAzure BastionAzure FirewallAzure Route ServerExpressRoute GatewayNetwork Virtual AppliancesVPN Gateway | YesYesYesYesYesNoYes
Data | RedisCacheAzure SQL Managed InstanceAzure Database for MySQL - Flexible ServerAzure Database for PostgreSQL - Flexible Server | YesYesYesYes
Analytics | Azure HDInsightAzure Databricks | No2No2
Identity | Azure Active Directory Domain Services | No
Containers | Azure Kubernetes Service (AKS)Azure Container Instance (ACI)Azure Container Service Engine with Azure Virtual Network CNI plug-inAzure Functions | No2YesNoYes
Web | API ManagementWeb AppsApp Service EnvironmentAzure Logic AppsAzure Container Apps environments | YesYesYesYesYes
Hosted | Azure Dedicated HSMAzure NetApp Files | YesYes
Azure Spring Apps | Deploy in Azure virtual network (VNet injection) | Yes
Virtual desktop infrastructure | Azure Lab Services | Yes
DevOps | Azure Load Testing | Yes
