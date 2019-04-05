1. Created on KCor windows machine instrument machine in `e:\YYYYMMDD\avg` as a `YYYYMMDD_HHMMSS_kcor.bin` file by socketcam.exe.  Header information is added by the LabVIEW k-cor observing.vi and the file is saved as `YYYYMMDD_HHMMSS_kcor.fts`.  

2. The .fts data file is transferred to `kodiak` via a samba share on windows that mounts z:\ to  `/data/kcor/` as the `kodiak` user `mlso`.  The LabVIEW vi that creates the .fts in `e:\YYYYMMDD\avg`, creates the folder (as needed) `z:\YYYYMMDD\` and does the real-time copy of the .fts file into `z:\YYYYMMDD\`   

3. `/home/ldm/luna/scripts/LDMLINKS` running on `kodiak` as user `ldm`, started and managed by `/home/ldm/luna/paahanaluna` peroidcily (Looks like the code claims every 30 seconds but the reality seems to be more like every 3-4 minutes), checks for new files in `/data/kcor/YYYYMMDD/` and creates a symbolic from the file to `/data/kcor/spool`.

4. The `LDM` software looks into the `/data/kcor/spool` directory to find new files which are placed into the LDM queue for a copy to HAO and the Mauna Loa Kcor pipeline.  (name? run by who? what script?)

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