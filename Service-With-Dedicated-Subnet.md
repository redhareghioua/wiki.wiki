# Deploy dedicated Azure services into virtual networks:

Dedicated' implies that only service specific resources can be deployed in this subnet and can't be combined with customer VM/VMSSs

|Category | Service 
|-- | -- |
|**Network **| [Application Gateway - WAF](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-ilb-arm?toc=/azure/virtual-network/toc.json) |
| | [Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview?toc=/azure/virtual-network/toc.json) |
| | [Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/overview?toc=/azure/virtual-network/toc.json) |
| | [Azure Route Server](https://learn.microsoft.com/en-us/azure/route-server/overview?toc=/azure/virtual-network/toc.json) |
| | [ExpressRoute Gateway](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways) |
| | [VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways?toc=/azure/virtual-network/toc.json) | 
|**Data **| [RedisCache](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet?toc=/azure/virtual-network/toc.json)|
| | [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview?toc=%2fazure%2fvirtual-network%2ftoc.json)|
| | [Azure Database for MySQL - Flexible Server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-vnet) |
| | [Azure Database for PostgreSQL - Flexible Server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-networking#private-access-vnet-integration) |
|Containers | [Azure Container Instance (ACI)](https://www.aka.ms/acivnet) |
| | Network CNI [plug-in](https://github.com/Azure/acs-engine/tree/master/examples/vnet)|
| Web | [API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet?toc=/azure/virtual-network/toc.json) |
| | [API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet?toc=/azure/virtual-network/toc.json) |
| | [Web Apps](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration?toc=/azure/virtual-network/toc.json) |
| | [App Service Environment](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration?toc=/azure/virtual-network/toc.json)|
| | [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/connect-virtual-network-vnet-isolated-environment-overview?toc=/azure/virtual-network/toc.json)|
| | [Azure Container Apps environments](https://learn.microsoft.com/en-us/azure/container-apps/networking) |
|Hosted |[Azure Dedicated HSM](https://learn.microsoft.com/en-us/azure/dedicated-hsm/?toc=/azure/virtual-network/toc.json) |
| | [Azure NetApp Files](https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-introduction?toc=/azure/virtual-network/toc.json) |
| Azure Spring Apps | [Deploy in Azure virtual network (VNet injection)](https://learn.microsoft.com/en-us/azure/spring-apps/how-to-deploy-in-azure-virtual-network)|
|Virtual desktop infrastructure  | [Azure Lab Services](https://learn.microsoft.com/en-us/azure/lab-services/how-to-connect-vnet-injection)|
| DevOps | [Azure Load Testing](https://learn.microsoft.com/en-us/azure/load-testing/concept-azure-load-testing-vnet-injection)|



It's recommended as a best practice to have these services in a dedicated subnet, but not a mandatory requirement imposed by the service


|Category | Service 
|-- | -- |
| compute | [Azure Batch](https://learn.microsoft.com/en-us/azure/batch/nodes-and-pools?toc=/azure/virtual-network/toc.json#virtual-network-vnet-and-firewall-configuration) |
|Analytics | [Azure HDInsight](https://learn.microsoft.com/en-us/azure/hdinsight/hdinsight-plan-virtual-network-deployment?toc=/azure/virtual-network/toc.json)|
| | [Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/scenarios/what-is-azure-databricks?toc=%2fazure%2fvirtual-network%2ftoc.json)|
| Containers | [Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/concepts-network?toc=/azure/virtual-network/toc.json) |

