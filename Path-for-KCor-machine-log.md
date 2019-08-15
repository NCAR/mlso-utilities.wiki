- KCor machine
Log created by `Kcor-make-machine-log.bat` which lives in `c:\2525-kcorona\trunk\software engineering\source-scripts`.  The script is triggered via a scheduled task that is launched at 7:00pm local time.
The script runs (g `ls -l *fts` in `e:\YYYYMMDD\avg`, which is the local disk for storing kcor during processing.
The results of the ls command are written to `z:\YYYYMMDD\YYYYMMDD.kcor.machine.log` (where z:\ is a samba mount to `kodiak:/data/kcor`).  The file is then copied to `y:\raw\YYYYMMDD\YYYYMMDD.kcor.machine.log` (where y:\ is the samba mount to `kodiak:/export/data1/Data/KCor`).  Samba mount is done by user `mlso`
- `kodiak.mlso.ucar.edu` 
- `mlsodata.hao.ucar.edu`