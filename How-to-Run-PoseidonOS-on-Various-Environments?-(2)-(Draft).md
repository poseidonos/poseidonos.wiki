# Items to do after running QEMU successfully.

## In order to run PoseidonOS successfully, you should check following items.

### 1. Kernel version of Linux running in QEMU.
Maybe default kernel version is 4.15 in ubuntu-18.04
But, the target kernel version of PoseidonOS is 5.3.0-23-generic.
So, you should upgrade kernel version to 5.3.0-23.generic 

`` $ sudo apt-get install linux-image-5.3.0-23-generic ``
 
`` $ reboot ``

After rebooting the QEMU, check the kernel version

`` $ uname -r ``

linux-image-5.3.0-23-generic


***


### 2. Follow the installation guide of PoseidonOS. 

Follow the installation guide of PoseidonOS in [README.md](https://github.com/poseidonos/poseidonos/blob/main/README.md)


***


### 3. Check configuration of PoseidonOS.

After successful installation of PoseidonOS, you should check configuration of PoseidonOS.
The default number of core in QEMU virtual machine is 8.
But, Current default configuration file assume 12 cores  ( This inconsistency will be fixed soon )

You have to change affinity_manager settings in pos.conf file (config/pos.conf , /etc/pos/pos.conf)

Default pos.conf has

"affinity_manager": {

      "use_config": true,

      "use_reactor_only": true,

      "reactor": "0",

      "event_reactor": "3",

      "general_usage": "6",

      "qos": "7",

      "meta_scheduler": "8",

      "meta_io": "9-10",

      "air": "11"

  }


Change affinity_manager settings to following numbers.


"affinity_manager": {

      "use_config": true,

      "use_reactor_only": true,

      "reactor": "0",

      "event_reactor": "1",

      "general_usage": "2",

      "qos": "3",

      "meta_scheduler": "4",

      "meta_io": "5-6",

      "air": "7"

  }




