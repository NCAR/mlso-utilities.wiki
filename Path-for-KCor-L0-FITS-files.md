1. Created on KCor instrument machine (name?) in `directory_name` by process/script
2. Transferred to `kodiak` at `/data/kcor/YYYYMMDD` by process/script
3. Transferred to `/export/data1/Data/KCor/raw/YYYYMMDD` by process/script
4. Transferred to `mlsodata` at `/hao/mlsodata1/Data/KCor/raw/YYYYMMDD` by LDM
5. Realtime pipeline processes L0 files to create higher level KCor products and places them on the archive via a cron job run as `mgalloy` on `kaula` via:

       */10 10-22 * * * LD_LIBRARY_PATH=/home/mgalloy/anaconda3/lib /hao/acos/sw/pipeline/kcor-pipeline/bin/runkcor_rt.sh production > /dev/null 2>&1