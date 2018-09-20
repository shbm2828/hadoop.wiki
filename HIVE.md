--create a table in hive named as orders.
CREATE TABLE orders(
order_id INT,
order_date STRING,
order_customer_id STRING,
order_status STRING
)
PARTITIONED BY (order_month STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
STORED AS TEXTFILE;

--load data from local file system to hive table.
LOAD DATA LOCAL INPATH 'home/shubham868/data/retail_db/orders/part-00000' INTO TABLE orders;