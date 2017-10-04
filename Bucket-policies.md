
Needed to use different suffix for `Resource` for actions `s3:GetObject` and `s3:ListBucket`:

```json
{
    "Version": "2012-10-17",
    "Id": "TempNickPolicy2AllowAllDeleteLater1507113646860",
    "Statement": [
        {
            "Sid": "AllowPublicRead",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::tempmobiletotestsdow-deployments-mobilehub-937613334/*"
        },
         {
            "Sid": "AllowPublicList",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::tempmobiletotestsdow-deployments-mobilehub-937613334*"
        },       
    ]
}
```

* https://stackoverflow.com/questions/26600137/how-can-i-set-a-policy-for-an-s3-bucket-that-allows-authenticated-users-to-list
