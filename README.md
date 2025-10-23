## Big Data Assignment: Stock Price
Áp dụng các công nghệ Big Data vào việc lưu trữ và xử lý các dữ liệu trên thị trường chứng khoán (cụ thể ở Thị trường Việt Nam).

## Tổng quan:
Mô phỏng hệ thống Big Data sử dụng Hadoop và Spark cho việc lưu trữ và xử lý dữ liệu chứng khoán (từ năm 2005 đến 2025)

## Mô hình hệ thống
Dữ liệu được lưu trữ trên một cụm HDFS bao gồm:
- 1 Namenode để quản lý các datanode
- 4 Datanode để lưu trữ dữ liệu. 
- 1 Spark Master và 4 Spark Workder để lấy dữ liệu và sử lý

## Công nghệ sử dụng:
- Hadoop 3.2.1 
- Spark 3.2.1
- Dùng nền tảng docker để xây dựng hệ thống mô phỏng.
- Sử dụng các image của nhóm Big Data Europe (bde2020) để tạo ra namenode, các datanode, dịch vụ yarn, sparkmaster và các sparkworker.
- Sử dụng image pyspark-notebook của jupyter để demo việc xử lý dữ liệu của cụm spark (xem file docker-compose.yml).

