Issue: Session hosts appear as "Unavailable" in the host pool.
Cause: The affected virtual machines do not have internet connectivity.
Root Cause: Enabling the NAT gateway will fix the issue.
This issue has been observed by multiple users, including within our own lab environment. After investigation, it was determined that enabling a NAT gateway for the subnets resolves the problem. Please see below for a summary of the issue and the recommended resolution:
		1.Session hosts remain in an Unavailable state.
 

1. The Health status displays Unavailable/Shutdown, even when the virtual machine is running.
	
	


1. The virtual machine is operating without any issues.
2. Below is one of my virtual machines that is currently experiencing an issue and is part of the host pool.


 
 
To investigate the VM issues, I accessed the machine via RDP using a jump server located within the same virtual network that has an enabled public IP. Upon connecting, I observed that the machine did not have internet access. Please refer to the screenshots below for more details.






 
To address this issue, I identified a solution involving the use of a NAT gateway. By enabling the NAT gateway for the subnets, outbound internet connectivity can be provided to private instances. In this scenario, our AVD machines utilize only private IP addresses rather than public ones. Accordingly, I have configured the NAT gateway and associated it with the subnet to which the AVD session hosts are assigned.
[What is Azure NAT Gateway? | Azure Docs](https://docs.azure.cn/en-us/nat-gateway/nat-overview)
Below is the step by step process to create the NAT gateway
1. Portal.azure.com
2. Go to NAT gateway
3. Create 
4. Fille the basic details
5. Click next, Outbound IP, ther we have to give public ip address name,next
6. Associate your subnets
7. Review + Create.














 
 




 
After enabled the NAT gateway  internet was enabled in the machine.




 
My all machines also goes back to available state