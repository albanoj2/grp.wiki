This section documents the steps taken to install the Lustre distributed file system on both the client and server virtual machines (VMs) used in the Lustre cluster used for the research conducted throughout the Spring 2015 semester. Section 1 contains the steps taken to create the VMs used as the Object Storage Severs (OSSs) and Object Storage Targets (OSTs); section 2 contains the steps taken to create the VMs used as the Metadata Servers (MDSs) and Metadata Targets (MDTs); section 3 contains the steps taken to create the VMs used as the Management Servers (MGSs) and Management Targets (MGTs). Finally, section 4 contains the steps taken to create the client VMs used to access the Lustre cluster. 

## Creating OSSs & OSTs
This section contains the steps required to create the VMs for an OSS or OST.
### Create a new virtual machine image
1. Press the **New** button at the top left of VirtualBox 
2. Select a name for the VM and set the **Type** of the VM to Linux and **Version** to Red Hat (64 bit) 
3. Press the **Next** button
4. Set the memory size to an appropriate size (this amount will change, depending on the environment in which the VM will be deployed)
5. Press the **Next** button
6. Create a virtual hard drive by selecting the **Create a virtual hard drive now**
7. Press the **Create** button
8. Select **VMDK (Virtual Machine Disk)**
9. Press the **Next** button
10. Select **Fixed Size**
11. Press the **Next** button
12. Select an appropriate size for the new virtual hard drive (similar to the selection of the size of memory for the VM, the size of the virtual hard drive will depend on the environment in which the VM is deployed)
13. Press the **Create** button
