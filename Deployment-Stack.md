This section details the stack used to deploy the Major Manager user interface
# Storage - [S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
* Amazon's Simple Storage Service
* Object storage service that provides scalability, data availability, security, and performance
* `npm run deploy` uses the AWS CLI to populate S3 with it's latest production build
# CDN - [Amazon CloudFront](https://aws.amazon.com/cloudfront/)
* CloudFront is a Content Delivery Network (CDN) service built for high performance, security, and developer convenience
* A SSL certificate, obtained from AWS's [Certificate Manger](https://aws.amazon.com/certificate-manager/) (ACM), is used by CloudFront to serve the S3 bucket securely with `https`
# DNS - [Route 53](https://aws.amazon.com/route53/)
* Route 53 is a highly available and scalable Domain Name System (DNS) web service
* It connects user requests to internet applications running on AWS (CloudFront) or on-premises
* The Major Manager uses Route 53 to define where to find the code to run in the browser when a user visits highstakesgolfpools.com
* Route 53 was also used to register the domain highstakesgolfpools.com