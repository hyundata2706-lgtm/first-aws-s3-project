# first-aws-s3-project

BẮT ĐẦU DỰ ÁN NÀY VỚI DỮ LIỆU TỪ YOUTUBE DATA (SOURCE: FROM KAGGLE)

1. Create IAM user ( thay thế cho root user để thực hiện các lệnh)
2. Create bucket ( for raw data)
  - Tạo ra raw_statistics_reference_data ( mục đích dùng để crawl data)
  - Tạo ra raw_statistics for future
3. CMD commands
  - aws configure : accessiD, accessToken, region: ap1-southeast-1
  - aws s3 ls  ( nếu ko bị lỗi thì đã chạy tốt)
  - Add json file to bucket
     + aws s3 cp . s3://<name_of_bucket>/youtube/raw_statistics_reference_data/
     + aws s3 cp <filename> s3://<name_of_bucket>/youtube/raw_statistics/region=<area>
4. Create crawlers
5. Code for break json file
