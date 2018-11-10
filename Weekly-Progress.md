### Week 1 (September 15-21, 2018)
* NLRED Assignment was allotted to us.
* Read a little about FreeBSD.
### Week 2 (September 22-28, 2018)
* Mid Semester Exams
### Week 3 (September 29-October 5, 2018)
* Started reading the paper on NLRED.
* Installed Git on our systems.
* Learned some Git commands and how to use them.
### Week 4 (October 6-12, 2018)
* Met our mentor Leslie Monis and discussed the project with him.
* Completely set up a GitHub Repository for this Project.
* Read RFC 7567 on Active Queue Management.
* Studied the ns-3 code for NLRED.
### Week 5 (October 13-19, 2018)
* Learned how to install FreeBSD on VMware Workstation from the handbook.
* Installed FreeBSD 11.2 version on VMware.
* Read about building custom kernels in FreeBSD.
### Week 6 (October 20-26, 2018)
* Found where the red algorithm is implemented in FreeBSD.
* Read about **pf.conf, ipfw and altq** from FreeBSD man pages.
### Week 7 (October 27- November 2, 2018)
* Discussed with other groups about configuring FreeBSD kernel.
* Modified the code of **altq_red.c** (sys/net/altq/altq_red.c) to implement the nlred algorithm.
### Week 8 (November 3-9, 2018)
* Found the lines where the changes are to be made
* Made change in `probd` formula. `probd = (2 * (rp->red_thmax - rp->red_thmin)* rp->red_inv_pmax) << FP_SHIFT;` to
  `probd = (2 * (rp->red_thmax - rp->red_thmin) * (rp->red_thmax - rp->red_thmin) * rp->red_inv_pmax) << FP_SHIFT;`
* Made change in the formula `d = fp_probd - count * fp_len;` to `d = fp_probd - count * fp_len * fp_len;`
* Made changes in the condition `if(arc4random() % d) < fp_len)` to `if(arc4random() % d) < (fp_len * fp_len))`
### Week 9 (November 10-15, 2018)
* Installed freeBSD in Virtual Box.
* Built and Installed GENERIC kernel on freeBSD.
* 
