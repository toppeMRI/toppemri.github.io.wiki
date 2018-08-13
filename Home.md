Welcome to the TOPPE wiki!

##  Wish list/TODO items:

* It seems necessary to prescribe a number of slices N larger than 'maxslice' in scanloop.txt; otherwise the scan will not start. This behavior began after upgrade to DV26. Fix, or at least include a mention of this in manual.
* 3D rotation (toppev2 only rotates in-plane)
* cardiac gating 
* RF and acquisition delays (myrfdel and daqdel) are generally different on each scanner. This should be included in the user guide, and the file 'timing.txt' used by playseq.m (to preview sequence in Matlab in movie/loop mode) should be updated accordingly.    
* use physical units in scanloop.txt
* try the CV 'rawmode' such that data is stored sequentially, rather than in different 'slices/echoes/views'. This is high priority.
