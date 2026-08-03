# CST8919 Lab 3: Cloud Governance Gone Rogue – Azure Policy Lab

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8919 DevOps - Security and Compliance

**Semester**: Summer 2026

---

## Demo Video

[https://youtu.be/XKldvn3M4SY](https://youtu.be/XKldvn3M4SY)

---

## Lab Summary

This lab is to provide hands on experience on creating and assigning Azure policies to enforce different policies. Requiring the creation of 3 very common policies.
1) Region restriction policy
2) Tag enforcement policy
3) Disabling Public IP address policy


## Policy Explanation

### Policy 1 : Region Lockdown
#### Policy Explanation
This blocks any resource from being created outside of CanadaCentral.

This is a very common policy to create due to regulatory requirements. As many regulatory requirements require data to be stored in specific location, so by using this policy it ensures that all resources created will comply with it. 
#### Policy Json

This checks the field location and see if it's value is canadacentral. If it is not then it denies the creation of the resource

Here is the policyRule section

```
{
    "policyRule": {
        "if": {
            "not": {
                "field": "location",
                "equals": "canadacentral"
            }
        },
        "then": {
            "effect": "deny"
        }
    }
}
```



### Policy 2: Mandatory Tagging
#### Policy Explanation
This blocks any resources that do not have a ProjectName tag in the tag section from being created

This is another very common policy used to help organize and tract resources. As many companies use tags to help breakdown budgets and cost analysis by separating the cost based on the tags (which helps see how much project/teams areusing) and keep track of resources 
#### Policy Json
This checks the field tag to see if one named ProjectName exist and if it does not it denies the creation of the resource

Here is the policyRule section

```
{
    "policyRule": {
      "if": {
        "field": "tags['ProjectName']",
        "exists": false
      },
      "then": {
        "effect": "deny"
      }
    }
}
```

### Policy 3: Block Public IPs
#### Policy Explanation
This blocks any resource that from creating a publicIPAddress, preventing any resource from accessing/enabling public IP.

This is also another common policy used for security. As allowing resources access to a public IP address, will add a vulnerability that anyone on the public internet can access the resource. This creates a security vulnerability and would allow attackers to access the resource. 
#### Policy Json
This checks the field type is a publicIPAddress and blocks the creation if it is

Here is the policyRule section

```
{
    "policyRule": {
      "if": {
        "field": "type",
        "equals": "Microsoft.Network/publicIPAddresses"
      },
      "then": {
        "effect": "deny"
      }
    }
}
```

## VM Test Screenshots 
### Deploy to East US
#### Region Error
![img1](./screenshots/TestCase1/eastus.png)
![img1](./screenshots/TestCase1/east_us_validation.png)

#### IP Error 
![img1](./screenshots/TestCase1/ip_error.png)


#### Tag Error
![img1](./screenshots/TestCase1/no_tag.png)
![img1](./screenshots/TestCase1/tag_error.png)

### Deploy Storage Account without ProjectName tag
#### Failure
![img1](./screenshots/TestCase2/StorageAccount_NoTags.png)
![img1](./screenshots/TestCase2/StorageAccount_Fail3.png)
![img1](./screenshots/TestCase2/StorageAccount_Fail1.png)
![img1](./screenshots/TestCase2/StorageAccount_Fail2.png)


#### Fix
![img1](./screenshots/TestCase2/StorageAccount_Fix.png)
![img1](./screenshots/TestCase2/StorageAccount_FixProof.png)
![img1](./screenshots/TestCase2/StorageAccount_Created_Proof.png)

### Deploy Public IP Address
![img1](./screenshots/TestCase3/PublicIP_Config1.png)
![img1](./screenshots/TestCase3/PublicIP_Config2.png)
![img1](./screenshots/TestCase3/PublicIP_Config3.png)
![img1](./screenshots/TestCase3/PublicIpFailure.png)


### Deploy VM in Central Canada with tag 
![img1](./screenshots/TestCase4/no_ip.png)
![img1](./screenshots/TestCase4/tags.png)
![img1](./screenshots/TestCase4/vm_proof0.png)
![img1](./screenshots/TestCase4/vm_proof1.png)
![img1](./screenshots/TestCase4/vm_proof2.png)
![img1](./screenshots/TestCase4/no_public_ip_proof.png)