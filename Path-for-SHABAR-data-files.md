- Gets into `kodiak.mlso.ucar.edu:/data/shabar` somehow.
- Something inserts SHABAR data into the LDM queue on `kodiak`.
- A new directory for the day's SHABAR data, and a link to it from `/home/ldm/data/shabar`, is created each morning by user `ldm` running on `mlsodata` via the cron task:

      01 19 * * * /home/ldm/bin/shabardir.sh

- LDM (running via user `ldm` on `mlsodata`) transfers the data to `/home/ldm/data/shabar`, which has been linked to `/hao/mlsodata1/Data/shabar/raw/YYYYMMDD`.