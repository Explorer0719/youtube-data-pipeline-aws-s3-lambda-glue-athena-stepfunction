Bronze Bucket Name - yt-data-pipeline-bronze
Silver Bucket Name - yt-data-pipeline-silver
Gold Bucket Name -   yt-data-pipeline-gold
Scripts Bucket Name- yt-data-pipeline-scripts


sns arn:
arn:aws:sns:ap-south-1:218504946367:yt-data-pipeline-alerts:9656df4a-9180-404a-91bf-da19ea35fbdd

Glue Bronze - yt_pipeline_bronze
Glue Silver - yt_pipeline_silver 
Glue Gold - yt_pipeline_gold

--bronze_database yt_pipeline_bronze
--bronze_table raw_statistics 
--silver_bucket yt-data-pipeline-silver
--silver_database yt_pipeline_silver 
--silver_table clean_statistics

--silver_database yt_pipeline_silver
--gold_bucket yt-data-pipeline-gold
--gold_database yt_pipeline_gold


