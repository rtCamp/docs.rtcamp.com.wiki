## Edit Bucket Policy 

![S3_Management_Console](http://git.rtcamp.com/uploads/static/docs-rtcamp-com/d08e02fd5e/S3_Management_Console.png)

Policy code in text format below:

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "Allow Public Access to All Objects",
			"Effect": "Allow",
			"Principal": "*",
			"Action": "s3:GetObject",
			"Resource": "arn:aws:s3:::docs.rtcamp.com/*"
		}
	]
}
```

## IAM User API Key

```
{
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::docs.rtcamp.com",
                "arn:aws:s3:::docs.rtcamp.com/*"
            ]
        }
    ]
}
```