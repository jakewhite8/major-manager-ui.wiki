This section details the stack used to deploy the Major Manager user interface
# [S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
* Amazon's Simple Storage Service
* Object storage service that provides scalability, data availability, security, and performance
* `npm run deploy` uses the AWS CLI to populate S3 with it's latest production build
# [Amazon CloudFront](https://aws.amazon.com/cloudfront/)
* CloudFront is a Content Delivery Network (CDN) service built for high performance, security, and developer convenience
* Major Manager uses AWS CloudFront to serve the S3 bucket securely with `https`
* A SSL certificate, obtained from AWS's Certificate Manger, is used by CloudFront to serve the interface as `https`
# Route 53