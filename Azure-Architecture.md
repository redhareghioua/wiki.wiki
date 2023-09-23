# Services that can be deployed into a virtual network

Category | Service | Dedicated1 Subnet
-- | -- | --
Compute | -Virtual machines: Linux or Windows -Virtual machine scale sets -Cloud Service: Virtual network (classic) only -Azure Batch | -No -No -No -No2
Network | -Application Gateway - WAF -Azure Bastion -Azure Firewall -Azure Route Server -ExpressRoute Gateway -Network Virtual Appliances -VPN Gateway | -Yes -Yes -Yes -Yes -Yes -No -Yes
Data | -RedisCache -Azure SQL Managed Instance -Azure Database for MySQL Flexible Server -Azure Database for PostgreSQL - Flexible Server | Yes -Yes -Yes -Yes
Analytics | -Azure HDInsight -Azure Databricks | No2 -No2
Identity | -Azure Active Directory Domain Services | No
Containers | Azure Kubernetes Service (AKS)Azure Container Instance (ACI)Azure Container Service Engine with Azure Virtual Network CNI plug-inAzure Functions | No2YesNoYes
Web | API ManagementWeb AppsApp Service EnvironmentAzure Logic AppsAzure Container Apps environments | YesYesYesYesYes
Hosted | Azure Dedicated HSMAzure NetApp Files | YesYes
Azure Spring Apps | Deploy in Azure virtual network (VNet injection) | Yes
Virtual desktop infrastructure | Azure Lab Services | Yes
DevOps | Azure Load Testing | Yes
