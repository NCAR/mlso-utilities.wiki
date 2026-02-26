Flow of a UCoMP L0 FITS file from collection to processing:

1. Level 0 FITS files are created on the UCoMP instrument machine (Windows).
2. Transfered to `kodiak:/data/ucomp/YYYYMMDD`. HOW?
3. Transferred to `dawn:/export/data1/Data/UCoMP/incoming/YYYYMMDD`. inotify
4. mahi processes the data nightly from cronjob:

   ``` console
   */10 19-23 * * * /hao/acos/sw/pipeline/ucomp-pipeline/bin/ucomp_eod_today.sh production > /dev/null 2>&1
   ```

   Every 10 minutes, this script checks for the machine log to appear in order to indicate all the level 0 data is present. Results appear in `dawn:/export/data1/Data/UCoMP/process/YYYYMMDD` and then distributed for the website and added to database.
5. Eventually, the raw and processed directories could be manually migrated by year to other servers. Locations are given in:

   ``` console
   /hao/dawn/Data/routing.cfg
   ```