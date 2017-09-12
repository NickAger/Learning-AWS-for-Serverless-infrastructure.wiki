Given a JSON such as:

```json
{
  "UserAgent": "MobileHub/1.0",
  "Version": "1.0",
  "CredentialsProvider": {
    "CognitoIdentity": {
      "Default": {
        "PoolId": "eu-west-2:xxxxxx-d1dd-43b2-90bb-07bea2d9cec0",
        "Region": "eu-west-2"
      }
    }
  },
  "IdentityManager": {
    "Default": {}
  },
  "CognitoUserPool": {
    "Default": {
      "PoolId": "eu-west-2_UeOgS1R4X",
      "AppClientId": "xxxxxxnv9dtumvk0tl838gk",
      "AppClientSecret": "xxxxxxxro5713qp9iaei2tn5gvms49otdgek5a1pabh3keqj4",
      "Region": "eu-west-2"
    }
  }
}

```

`AWSInfo` returns the contents as an array of dictionaries:

```swift
    let awsInfo = AWSInfo()
    print("awsInfo.rootInfoDictionary = \(awsInfo.rootInfoDictionary)")
```

which gives:

```
awsInfo.rootInfoDictionary = ["CredentialsProvider": {
    CognitoIdentity =     {
        Default =         {
            PoolId = "eu-west-2:f1b206c8-d1dd-43b2-90bb-07bea2d9cec0";
            Region = "eu-west-2";
        };
    };
}, "CognitoUserPool": {
    Default =     {
        AppClientId = 658lsfo11nv9dtumvk0tl838gk;
        AppClientSecret = gs708v7s1ro5713qp9iaei2tn5gvms49otdgek5a1pabh3keqj4;
        PoolId = "eu-west-2_UeOgS1R4X";
        Region = "eu-west-2";
    };
}, "IdentityManager": {
    Default =     {
    };
}, "UserAgent": MobileHub/1.0, "Version": 1.0]

```
