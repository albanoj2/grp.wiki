# Introduction
This section documents the steps taken to install the Lustre distributed file system on both the client and server virtual machines (VMs) used in the Lustre cluster used for the research conducted throughout the Spring 2015 semester. Section 1 contains the steps taken to create the VMs used as the Object Storage Severs (OSSs) and Object Storage Targets (OSTs); section 2 contains the steps taken to create the VMs used as the Metadata Servers (MDSs) and Metadata Targets (MDTs); section 3 contains the steps taken to create the VMs used as the Management Servers (MGSs) and Management Targets (MGTs). Finally, section 4 contains the steps taken to create the client VMs used to access the Lustre cluster. 

# Creating OSSs & OSTs

## Installing Packages
In order for a Lustre server to operate correctly, the following packages must be installed:

* [`kernel-2.6.32-431.20.3.el6_lustre.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/kernel-2.6.32-431.20.3.el6_lustre.x86_64.rpm)
* [`kernel-firmware-2.6.32-431.20.3.el6_lustre.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/kernel-firmware-2.6.32-431.20.3.el6_lustre.x86_64.rpm)
* [`lustre-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/lustre-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm)
* [`lustre-iokit-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/lustre-iokit-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm)
* [`lustre-modules-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/lustre-modules-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm)
* [`lustre-osd-ldiskfs-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/lustre-osd-ldiskfs-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm)
* [`lustre-tests-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/lustre-tests-2.6.0-2.6.32_431.20.3.el6_lustre.x86_64.x86_64.rpm)
* [`libcom_err-1.42.12.wc1-7.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libcom_err-1.42.12.wc1-7.el6.x86_64.rpm)
* [`libss-1.42.12.wc1-7.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libss-1.42.12.wc1-7.el6.x86_64.rpm)
* [`e2fsprogs-1.42.12.wc1-7.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/e2fsprogs-1.42.12.wc1-7.el6.x86_64.rpm)
* [`e2fsprogs-libs-1.42.12.wc1-7.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/e2fsprogs-libs-1.42.12.wc1-7.el6.x86_64.rpm)
* [`compat-openmpi-1.4.3-1.2.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/compat-openmpi-1.4.3-1.2.el6.x86_64.rpm)
* [`environment-modules-3.2.10-1.el6_5.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/environment-modules-3.2.10-1.el6_5.x86_64.rpm)
* [`libesmtp-1.0.4-15.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libesmtp-1.0.4-15.el6.x86_64.rpm)
* [`libgfortran-4.4.7-11.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libgfortran-4.4.7-11.el6.x86_64.rpm)
* [`libgssglue-0.1-11.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libgssglue-0.1-11.el6.x86_64.rpm)
* [`libibverbs-1.1.8-3.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/libibverbs-1.1.8-3.el6.x86_64.rpm)
* [`librdmacm-1.0.18.1-1.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/librdmacm-1.0.18.1-1.el6.x86_64.rpm)
* [`plpa-libs-1.3.2-2.1.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/plpa-libs-1.3.2-2.1.el6.x86_64.rpm)
* [`sg3_utils-1.28-6.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/sg3_utils-1.28-6.el6.x86_64.rpm)
* [`tcl-8.5.7-6.el6.x86_64.rpm`](https://github.com/albanoj2/grp/raw/master/lustre-packages/server/tcl-8.5.7-6.el6.x86_64.rpm)

This list includes all core Lustre server packages, as well as the dependencies required by each of these core packages. The core Lustre server packages can be found at the following repositories

* [Lustre server packages](https://downloads.hpdd.intel.com/public/lustre/latest-feature-release/el6/server/RPMS/x86_64/)
* [E2fsprogs packages](https://downloads.hpdd.intel.com/public/e2fsprogs/1.42.12.wc1/el6/RPMS/x86_64/)

The remaining packages (dependency packages) can be found through [RPM Bone](rpm.pbone.net) and [RPM Find](http://rpmfind.net/). The versions of the files used to install Lustre on the OSSs used in this GRP are aggregated into a single directory within this repository, [found here](https://github.com/albanoj2/grp/tree/master/lustre-packages/server).

In order to install these packages, each was downloaded to a single, shared directory. This directory was then mounted within the OSS VM (see [this article](https://www.hieule.info/computer/sharing-files-and-folders-with-linux-guest-os-in-vmware-player/) for more information on creating a shared directory through VMWare). Enter this shared directory containing the packages listed above and execute the following command

    yum install --nogpgcheck ./*

