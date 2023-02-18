This section details the stack used to deploy the Major Manager user interface
# [S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
* Amazon's Simple Storage Service
* Object storage service that provides scalability, data availability, security, and performance
* `npm run deploy` uses the AWS CLI to populate S3 with it's latest production build
# [Amazon CloudFront](https://aws.amazon.com/cloudfront/)
* CloudFront is a Content Delivery Network (CDN) service built for high performance, security, and developer convenience
* A SSL certificate, obtained from AWS's [Certificate Manger](https://aws.amazon.com/certificate-manager/) (ACM), is used by CloudFront to serve the S3 bucket securely with `https`
## [Route 53](https://aws.amazon.com/route53/)
* A highly available and scalable Domain Name System (DNS) web service
* Connects user requests to internet applications running on AWS or on-premises
* 