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
1. `rp->red_probd = (2 * (rp->red_thmax - rp->red_thmin)* rp->red_inv_pmax) << FP_SHIFT;` to
  `rp->red_probd = (2 * (rp->red_thmax - rp->red_thmin) * (rp->red_thmax - rp->red_thmin) * rp->red_inv_pmax) << FP_SHIFT;`   Line 310
2. `d = fp_probd - count * fp_len;` to `d = fp_probd - count * fp_len * fp_len;`  Line 500
3. `if(arc4random() % d) < fp_len)` to `if(arc4random() % d) < (fp_len * fp_len))` Line 514


