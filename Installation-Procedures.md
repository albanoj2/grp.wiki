# Introduction
This section documents the steps taken to install the Lustre distributed file system on both the client and server virtual machines (VMs) used in the Lustre cluster used for the research conducted throughout the Spring 2015 semester. Section 1 contains the steps taken to create the VMs used as the Object Storage Severs (OSSs) and Object Storage Targets (OSTs); section 2 contains the steps taken to create the VMs used as the Metadata Servers (MDSs) and Metadata Targets (MDTs); section 3 contains the steps taken to create the VMs used as the Management Servers (MGSs) and Management Targets (MGTs). Finally, section 4 contains the steps taken to create the client VMs used to access the Lustre cluster. 

# Creating OSSs & OSTs
This section contains the steps required to create the VMs for an OSS or OST.
## Create a new virtual machine image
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

Once the VM has been created, execute the following steps in order to prepare the VM for installing the CentOS operating system. These steps, such as enabling internet access and selecting installation media, are required to ensure that this operating system can install properly.

<img src="https://cloud.githubusercontent.com/assets/4461116/6230616/125f213c-b68f-11e4-8363-a7489b85c3b5.png" align="right" />

1. Right click on the newly created VM and select the **Settings...** option
2. Select **Network** from the settings categories in the left column
3. With **Adapter 1** selected (this is selected by default), change the **Attach to** option to **Bridged Adapter** (this option bypasses the network stack of the host machine and directly interfaces with the VM, providing the VM with direct internet access)
4. Select **Storage** from the settings categories in the left column
5. Select **Controller: IDE** from the **Storage Tree**
6. Press the **Create CD/DVD Device** button to the right of the **Controller: IDE** heading (highlighted in the black square in the image to the right)
7. Press the **Choose Disk** button
8. Select the CentOS ISO image to boot from (in this case, called `CentOS-6.6-x86_64-bin-DVD1.iso`)
9. Press the **OK** button
