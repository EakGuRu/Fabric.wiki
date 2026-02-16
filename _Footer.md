<img width="1792" height="312" alt="Screenshot 2026-02-16 162712" src="https://github.com/user-attachments/assets/0e501a6a-100a-40f2-ab8c-b6bc41bec84b" />

***
**Latest Processed Data**
For the Script Activity “Latest Processed Data”
`select top 1 
latest_processed_pickup 
from metadata.processing_log 
where table_processed = 'staging_nyctaxi_yellow'
order by latest_processed_pickup desc;`
***
