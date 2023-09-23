# Services that can be deployed into a virtual network
<html>
<body>
<!--StartFragment-->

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

<!--EndFragment-->
</body>
</html>
Category	Service	Dedicated1 Subnet
Compute	Virtual machines: [Linux](https://learn.microsoft.com/en-us/previous-versions/azure/virtual-machines/linux/infrastructure-example?toc=%2fazure%2fvirtual-network%2ftoc.json) or [Windows](https://learn.microsoft.com/en-us/previous-versions/azure/virtual-machines/windows/infrastructure-example?toc=%2fazure%2fvirtual-network%2ftoc.json)
[Virtual machine scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-existing-vnet?toc=/azure/virtual-network/toc.json)
[Cloud Service](https://learn.microsoft.com/en-us/previous-versions/azure/reference/jj156091(v=azure.100)): Virtual network (classic) only
[Azure Batch](https://learn.microsoft.com/en-us/azure/batch/nodes-and-pools?toc=/azure/virtual-network/toc.json#virtual-network-vnet-and-firewall-configuration)	No
No
No
No2
Network	[Application Gateway - WAF](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-ilb-arm?toc=/azure/virtual-network/toc.json)
[Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview?toc=/azure/virtual-network/toc.json)
[Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/overview?toc=/azure/virtual-network/toc.json)
[Azure Route Server](https://learn.microsoft.com/en-us/azure/route-server/overview?toc=/azure/virtual-network/toc.json)
[ExpressRoute Gateway](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways)
[Network Virtual Appliances](https://learn.microsoft.com/en-us/windows-server/networking/sdn/manage/use-network-virtual-appliances-on-a-vn)
[VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways?toc=/azure/virtual-network/toc.json)	Yes
Yes
Yes
Yes
Yes
No
Yes
Data	[RedisCache](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet?toc=/azure/virtual-network/toc.json)
[Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview?toc=%2fazure%2fvirtual-network%2ftoc.json)
[Azure Database for MySQL - Flexible Server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-vnet)
[Azure Database for PostgreSQL - Flexible Server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-networking#private-access-vnet-integration)	Yes
Yes
Yes
Yes
Analytics	[Azure HDInsight](https://learn.microsoft.com/en-us/azure/hdinsight/hdinsight-plan-virtual-network-deployment?toc=/azure/virtual-network/toc.json)
[Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/scenarios/what-is-azure-databricks?toc=%2fazure%2fvirtual-network%2ftoc.json)	No2
No2
Identity	[Azure Active Directory Domain Services](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-create-instance?toc=/azure/virtual-network/toc.json)	No
Containers	[Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/concepts-network?toc=/azure/virtual-network/toc.json)
[Azure Container Instance (ACI)](https://www.aka.ms/acivnet)
[Azure Container Service Engine](https://github.com/Azure/acs-engine) with Azure Virtual Network CNI [plug-in](https://github.com/Azure/acs-engine/tree/master/examples/vnet)
[Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options#virtual-network-integration)	No2
Yes
No
Yes
Web	[API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet?toc=/azure/virtual-network/toc.json)
[Web Apps](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration?toc=/azure/virtual-network/toc.json)
[App Service Environment](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration?toc=/azure/virtual-network/toc.json)
[Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/connect-virtual-network-vnet-isolated-environment-overview?toc=/azure/virtual-network/toc.json)
[Azure Container Apps environments](https://learn.microsoft.com/en-us/azure/container-apps/networking)
Yes
Yes
Yes
Yes
Yes
Hosted	[Azure Dedicated HSM](https://learn.microsoft.com/en-us/azure/dedicated-hsm/?toc=/azure/virtual-network/toc.json)
[Azure NetApp Files](https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-introduction?toc=/azure/virtual-network/toc.json)
Yes
Yes
Azure Spring Apps	[Deploy in Azure virtual network (VNet injection)](https://learn.microsoft.com/en-us/azure/spring-apps/how-to-deploy-in-azure-virtual-network)
Yes
Virtual desktop infrastructure	[Azure Lab Services](https://learn.microsoft.com/en-us/azure/lab-services/how-to-connect-vnet-injection)
Yes
DevOps	[Azure Load Testing](https://learn.microsoft.com/en-us/azure/load-testing/concept-azure-load-testing-vnet-injection)
Yes