### Step 1 Downloading
* Download and Install Virtual Box from [VB Download](https://www.virtualbox.org/wiki/Downloads).
* Download FreeBSD .iso file from official [FreeBSD Download](https://download.freebsd.org/ftp/releases/amd64/amd64/ISO-IMAGES/11.2/)(Preferably dvd1.iso).
### Step 2 Installing
* Create new machine in Virtual Box using the FreeBSD iso file.
* Follow this [steps](https://www.freebsd.org/doc/handbook/bsdinstall.html) to install FreeBSD.
### Step 3 Building Kernel
* Change to this directory: `cd /usr/src`
* Compile the GENERIC kernel: `make buildkernel KERNCONF=GENERIC`
* Install the kernel: `make installkernel KERNCONF=GENERIC`
* Shutdown the system and reboot into the new kernel
### Step 4 Changing the code
* Find the file **altq_red.c** in directory `usr/src/net/altq/`
* Make these following changes to implement NLRED:
1. 


