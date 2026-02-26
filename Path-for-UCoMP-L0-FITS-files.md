Flow of a UCoMP L0 FITS file from collection to processing to archiving:

1. Level 0 FITS files are created on the UCoMP instrument machine (Windows). ([TODO]: details needed)
2. Transfered to `kodiak:/data/ucomp/YYYYMMDD`. ([TODO]: details needed)
3. Transferred to `dawn:/export/data1/Data/UCoMP/incoming/YYYYMMDD` with an `inotify`. ([TODO]: details needed)
4. mahi processes the data nightly via a bash script (which launches an IDL script) launched from a cronjob:

   ``` console
   */10 19-23 * * * /hao/acos/sw/pipeline/ucomp-pipeline/bin/ucomp_eod_today.sh production > /dev/null 2>&1
   ```

   Every 10 minutes, this script checks for the machine log to appear in order to indicate all the level 0 data is present. Results appear in `dawn:/export/data1/Data/UCoMP/process/YYYYMMDD` and then distributed for the website and added to database.
5. As part of the nightly processing, a level 0 tarball is created and placed in `/hao/dawn/Data/archive-queue/ucomp`.
6. The gateway daemon is always running, getting restarted nightly with:

   ``` console
   0 0 * * * /home/mgalloy/projects/mlso-utilities/bin/gateway.sh restart remote ucomp
   ```

   The gateway daemon `scp`s the level 0 tarball to `data-access:/glade/campaign/collections/corona/archive/ucomp/YYYY`.
7. Level 0 tarballs are manually copied to quasar and quasar DR (disaster recovery) in bulk yearly.
8. Eventually, the raw and processed directories could be manually migrated by year to other servers. Locations are given in:

   ``` console
   /hao/dawn/Data/routing.cfg
   ```