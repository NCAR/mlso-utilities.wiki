1. Created on KCor Windows machine instrument machine in `e:\YYYYMMDD\avg` as a `YYYYMMDD_HHMMSS_kcor.bin` file by socketcam.exe.  Header information is added by the LabVIEW k-cor observing.vi and the file is saved as `YYYYMMDD_HHMMSS_kcor.fts`.  

2. The .fts data file is transferred to `kodiak` via a samba share on windows that mounts z:\ to  `/data/kcor/` as the `kodiak` user `mlso`.  The LabVIEW vi that creates the .fts in `e:\YYYYMMDD\avg`, creates the folder (as needed) `z:\YYYYMMDD\` and does the real-time copy of the .fts file into `z:\YYYYMMDD\`   

3. `/home/ldm/luna/scripts/LDMLINKS` running on `kodiak` as user `ldm`, started and managed by `/home/ldm/luna/paahanaluna` Loops thru all the new files in `/data/kcor/YYYYMMDD/` creating symbolic links between the new files and `/data/kcor/spool/` and copying the file to `/export/data1/Data/KCor/raw/` The filename is appended to `/data/kcor/spool/.todayslinks`.  It then takes a 30-second "nap" to wait for more fits files to be created.   The new file check is done with this command:
`set Num = 'ls -1rt --file-type | grep -v spool | grep -v / | wc'`  `if ( $Num[1] != 0 )`    LDMLINKS also has a concept of a file being too young; where the script will wait until the timestamp returned from `ls -l`, is older than the current timestamp returned by `date`, but waiting 2 seconds at a time until the condition is met.  This check takes up about 1/2 the lines in LDMLINKS file so it must be or have been important at one point.

4. `/home/ldm/bin/datapoll.sh` running on `kodiak` as user `ldm`, started and managed by `/home/ldm/bin/runLDM.sh`.  `datapoll.sh` searches for new files across all of the spool directories listed in `/home/ldm/Environ` including `/data/kcor/spool`.  When it finds a new file the link is moved from `/data/kcor/spool` to `/home/ldm/data/datastor/kcor` the file is then gziped and the new gziped file is linked to `/home/ldm/data/stage1/kcor/`.   datapoll.sh has 2 sleep conditions first it waits 10 seconds before starting any of the moving/gzip for each of the spool directories (Doesn't seem like it is waiting to make sure a command properly completely or a file finished copying looks like it just waits).  Then once all the directories have been polled/move/copied the script does another 30-second wait (here I think the plan is to ensure data is available for the next polling pass.

5. `/home/ldm/bin/qfeeder.sh` running on `kodiak` as user `ldm`, started and managed by `/home/ldm/bin/runLDM.sh`. qfeeder.sh is the script that actually injects files into the LDM software.  For each queue/(spool) type managed by qfeeder.sh  The script searches for all data files in stage1 (for kcor this looks is `/home/ldm/data/stage1/kcor/`).  the stage1 file is then inserched into the ldm queue with: `pqinsert -xvl $GENERALLOG $datafile` where `$GENERALLOG=/home/ldm/logs/xferlog.today` as defined in `/home/ldm/Envrion` and `$datafile=/home/ldm/data/stage1/kcor/YYYYMMDD_HHMMSS.fts` as linked to by `datapoll.sh`  After injection via pqinsert, the file is moved from `/home/ldm/data/stage1/kcor/YYYYMMDD_HHMMSS.fts` to `/home/ldm/data/stage2/kcor/YYYYMMDD_HHMMSS.fts`.   

For some reason (to limit bandwidth I think), the qfeeder.sh will only insert a set number of files (per filetype) each time the loop cycles.    Then once all directories have been polled qfeeder.sh sleeps for 180 seconds. This 180 second appears to be related to the expected ACOS/mk4 data cadianace.   Until July 31, 2019, kcor was limited to 12 images per cycle (180/12=15seconds/image).  To suppose faster kcor data the limit is now set to 200 and should support all possible data rates avaiable with the current version of scoketcam. will now support .9second images.


5. Transferred to `/export/data1/Data/KCor/raw/YYYYMMDD` by process/script (name? run by who?) where it is processed by the `kodiak` KCor pipeline as a cron job run by `mgalloy` on `kodiak` via:

       */2 6-18 * * * /home/mgalloy/production-pipeline/kcor-pipeline/bin/runkcor_rt.sh production > /dev/null 2>&1
       */30 15-19 * * * /home/mgalloy/production-pipeline/kcor-pipeline/bin/runkcor_eod.sh production > /dev/null 2>&1

   Results are placed in:

       /export/data1/Data/KCor/{archive,calib_files,engineering,fullres,logs,nrgf,process,raw}

   and the L0 files are moved by the pipeline as it processes them to:

       /export/data1/Data/KCor/raw/YYYYMMDD/level0

   Results older than 14 days are scrubbed via a cron job run by `mgalloy` on `kodiak` via:

       0 1 * * * /home/mgalloy/bin/scrub_rt_kcor_files.sh

   Results are picked up by the CME detection code which runs via a cron job run by `mgalloy` on `kodiak` via:

       0,5,15,25,35,45,55 6-18 * * * /home/mgalloy/production-pipeline/kcor-pipeline/cme_detection/check_cme_det_realtime.sh > /dev/null 2>&1

   CME detection results are placed in:

       /export/data1/Data/KCor/{cme_movies,hpr,hpr_diff,logs}

6. KCor L0 files are inserted into the LDM queue by script (name?).

5. KCor L0 files are transferred to `mlsodata` at `/hao/mlsodata1/Data/KCor/raw/YYYYMMDD` by the LDM process run by `ldm` and configured via files in `~ldm/etc`. A cron job run as `ldm` on `mlsodata` that creates the raw directory for the day and makes a link to it at `~/ldm/data/kcor` via:

       00 01 * * * /home/ldm/bin/kcordir.sh

7. KCor pipeline processes L0 files to create higher level KCor products and places them on the archive via a cron job run by `mgalloy` on `kaula` via:

       */10 10-22 * * * LD_LIBRARY_PATH=/home/mgalloy/anaconda3/lib /hao/acos/sw/pipeline/kcor-pipeline/bin/runkcor_rt.sh production > /dev/null 2>&1
       */30 19-23 * * * LD_LIBRARY_PATH=/home/mgalloy/anaconda3/lib /hao/acos/sw/pipeline/kcor-pipeline/bin/runkcor_eod.sh production > /dev/null 2>&1

   L0 files are moved by the pipeline as it processes them to:

       /hao/mlsodata1/Data/KCor/raw/YYYYMMDD/level0

8. Eventually, the `raw` directories are manually migrated by year to other servers. Locations are given in:

       /hao/kaula1/Data/KCor/routing.cfg