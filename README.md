# EXPERIMENT 4: Asset-Oriented Risk Assessment of Storage Assets in AWS and Azure

## Objective

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and overall risk level.

## 1. Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:

   - Bucket name
   - AWS Region
   - Number and type of objects

**Screenshot:** S3 Bucket Overview
<img width="1048" height="497" alt="image" src="https://github.com/user-attachments/assets/4196e82c-4737-435f-bfc8-3c32532fc483" />



## Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Navigate to the **Permissions** tab.
3. Locate **Block public access (bucket settings)**.
4. Check the **Block all public access** setting.

### Record

| Configuration | Assessment |
|---|---|
| ON | Secure configuration against public access |
| OFF | Potential public-access risk; requires further investigation |

**Screenshot:** Block Public Access Settings

<img width="1042" height="495" alt="image" src="https://github.com/user-attachments/assets/ebf78d9a-9427-4c8d-8598-a2599c583178" />


## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record its current status:

   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning

<img width="1035" height="525" alt="image" src="https://github.com/user-attachments/assets/3df0640c-a5fd-4c8b-9cde-0ab744d99708" />


## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption
<img width="1038" height="528" alt="image" src="https://github.com/user-attachments/assets/d1f3d85b-c426-4cc6-8b9a-02ec8a36e720" />

## Step 6: Check Bucket Policy

1. Navigate to the **Permissions** tab.
2. Locate the **Bucket policy** section.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy Section

<img width="1037" height="522" alt="image" src="https://github.com/user-attachments/assets/eab34e0c-d926-4b75-9c47-95be74cd8c95" />



## Step 7: Check Object Ownership and ACL

1. In the **Permissions** tab, locate **Object Ownership**.
2. Record the current configuration.

### Common Secure Configuration: Bucket Owner Enforced

This configuration means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

**Screenshot:** Object Ownership
<img width="1037" height="522" alt="image" src="https://github.com/user-attachments/assets/2bf6b63a-b3dd-4caa-955c-9a0b1e28446e" />


## Step 8: Check Server Access Logging

1. Navigate to the **Properties** tab.
2. Locate **Server access logging**.
3. Record whether it is:

   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging
<img width="1040" height="530" alt="image" src="https://github.com/user-attachments/assets/e7d49ce4-a14b-40e2-bf85-f3e1af0cfcec" />

---

## Conclusion

The experiment demonstrates how asset-oriented risk assessment can be performed on cloud storage services. By examining AWS S3 configurations and identifying potential vulnerabilities, security risks can be evaluated based on their likelihood and impact.

Implementing appropriate security controls, such as access restrictions, encryption, versioning, and logging, helps protect cloud storage assets against unauthorized access, data loss, and other security threats.
