# 🧪 Amazon S3 — Day 08 Practical Lab

### Private bucket · Versioning · Recovery · Lifecycle · HTTPS policy · Presigned URL

> **Status: NOT EXECUTED.** This is a **PowerShell 5.1 + AWS CLI v2** runbook, not proof that AWS resources were created. Run commands one section at a time. AWS Region: `ap-southeast-2`.

> [!CAUTION]
> S3 is **pay-as-you-go** (some eligible accounts have free allowances). Storage, request, transfer and version retention may cost money. Use a dedicated throwaway bucket, never production data. Existing AWS Organizations SCPs can deny operations even if your role has permissions.

## 🎯 Lab objectives

1. Create a **private**, region-specific bucket with versioning enabled.
2. Upload `index.html`, overwrite it, delete it and restore an earlier version.
3. Add 30-day Standard-IA transition and 90-day current expiration for `archive/`.
4. Apply a bucket policy that denies non-HTTPS client requests.
5. Generate a presigned URL for **300 seconds** and test in an incognito window.
6. Inspect encryption / access controls and **clean up all versions**.

## 0 — Check account, region and command environment

Run in **Windows PowerShell 5.1**:

```powershell
aws --version
aws sts get-caller-identity
$Region = "ap-southeast-2"
$AccountId = (aws sts get-caller-identity --query Account --output text).Trim()
$Bucket = ("aws30-vinay-s3-{0}-{1}" -f $AccountId, (Get-Random -Minimum 10000 -Maximum 99999)).ToLower()
$Bucket
```

**Why:** Bucket names must be unique. These variables work **only in this PowerShell session**; save `$Bucket` if you open a new terminal.

## 1 — Create a private, versioned bucket

```powershell
aws s3api create-bucket --bucket $Bucket --region $Region --create-bucket-configuration LocationConstraint=$Region
aws s3api put-public-access-block --bucket $Bucket --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-ownership-controls --bucket $Bucket --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]'
aws s3api put-bucket-versioning --bucket $Bucket --versioning-configuration Status=Enabled
aws s3api get-public-access-block --bucket $Bucket
aws s3api get-bucket-versioning --bucket $Bucket
aws s3api get-bucket-encryption --bucket $Bucket
```

**Expected:** Four public-access protections are `true`; versioning is `Enabled`; new objects use default encryption (normally SSE-S3). If the last query shows a different supported encryption mode, inspect it rather than overwriting account defaults.

## 2 — Upload, overwrite and delete

```powershell
"Version 1 - My first S3 file" | Set-Content -Path .\index.html
aws s3 cp .\index.html "s3://$Bucket/index.html" --region $Region

"Version 2 - File was updated" | Set-Content -Path .\index.html
aws s3 cp .\index.html "s3://$Bucket/index.html" --region $Region

aws s3api list-object-versions --bucket $Bucket --prefix "index.html" --region $Region --output table

aws s3 rm "s3://$Bucket/index.html" --region $Region
aws s3api list-object-versions --bucket $Bucket --prefix "index.html" --region $Region --output json
```

**What happened:** Two uploads generated distinct object versions. A regular delete added a **delete marker** and made plain `GetObject` appear missing.

## 3 — Recover the deleted object

The simplest recovery is to remove only the *current delete marker*:

```powershell
$MarkerId = aws s3api list-object-versions --bucket $Bucket --prefix "index.html" --query "DeleteMarkers[?IsLatest==\`true\`].VersionId | [0]" --output text --region $Region
$MarkerId
aws s3api delete-object --bucket $Bucket --key "index.html" --version-id $MarkerId --region $Region
aws s3 cp "s3://$Bucket/index.html" .\recovered.html --region $Region
Get-Content .\recovered.html
```

**Expected:** `Version 2 - File was updated` appears. If you instead want **Version 1**, inspect `list-object-versions` and download the earlier version using:

```powershell
# Replace PAST_VERSION_ID with a real version ID from the list
aws s3api get-object --bucket $Bucket --key "index.html" --version-id PAST_VERSION_ID .\original.html --region $Region
```

> [!IMPORTANT]
> Use a real version ID. **Deleting a version by ID is permanent**; do not confuse an object version with a delete marker.

## 4 — Add an S3 Lifecycle rule

This rule targets only `archive/`; it transitions eligible objects to `STANDARD_IA` after 30 days and expires the **current version** after 90 days.

```powershell
$Lifecycle = @{
  Rules = @(
    @{
      ID = "archive-30days-IA-90days-expire"
      Status = "Enabled"
      Filter = @{ Prefix = "archive/" }
      Transitions = @(@{ Days = 30; StorageClass = "STANDARD_IA" })
      Expiration = @{ Days = 90 }
    }
  )
} | ConvertTo-Json -Depth 10
[System.IO.File]::WriteAllText((Join-Path (Get-Location) "lifecycle.json"), $Lifecycle, (New-Object System.Text.UTF8Encoding($false)))

aws s3api put-bucket-lifecycle-configuration --bucket $Bucket --lifecycle-configuration file://lifecycle.json --region $Region
aws s3api get-bucket-lifecycle-configuration --bucket $Bucket --region $Region
```

**Important:** This does **not** immediately move a fresh object. Under current defaults, objects **under 128 KB** will not transition, and Standard-IA has minimum billing rules. In a versioned bucket, current-version expiration adds a delete marker and **does not delete older versions**.

## 5 — Deny non-HTTPS requests

Create a bucket policy with the bucket's real ARN. The AWS service-principal exception reduces the risk of breaking AWS service integrations.

```powershell
$Policy = @{
  Version = "2012-10-17"
  Statement = @(
    @{
      Sid = "DenyInsecureTransport"
      Effect = "Deny"
      Principal = "*"
      Action = "s3:*"
      Resource = @("arn:aws:s3:::$Bucket", "arn:aws:s3:::$Bucket/*")
      Condition = @{
        Bool = @{ "aws:SecureTransport" = "false" }
        BoolIfExists = @{ "aws:PrincipalIsAWSService" = "false" }
      }
    }
  )
} | ConvertTo-Json -Depth 12
[System.IO.File]::WriteAllText((Join-Path (Get-Location) "https-only-policy.json"), $Policy, (New-Object System.Text.UTF8Encoding($false)))

aws s3api put-bucket-policy --bucket $Bucket --policy file://https-only-policy.json --region $Region
aws s3api get-bucket-policy --bucket $Bucket --region $Region --query Policy --output text
```

**Expected:** A bucket-policy JSON document containing `DenyInsecureTransport`. It does not grant public access.

## 6 — Presign a private object for 5 minutes

```powershell
$Url = aws s3 presign "s3://$Bucket/index.html" --expires-in 300 --region $Region
$Url
```

**Test:** Paste the URL into an **incognito/private browser window** without AWS console login. The file should load if the signer has `s3:GetObject` and credentials remain valid. After expiration it should fail (often `AccessDenied` or signature expiration). **Do not commit or publicly share the URL.**

**Troubleshooting:** For assumed roles, the session must still be valid and permitted to get the object. If a role/SCP/bucket policy denies `GetObject`, generating the URL alone does not make it work.

## 7 — Verify bucket security

```powershell
aws s3api get-bucket-location --bucket $Bucket
aws s3api get-public-access-block --bucket $Bucket
aws s3api get-bucket-versioning --bucket $Bucket
aws s3api get-bucket-ownership-controls --bucket $Bucket
aws s3api get-bucket-encryption --bucket $Bucket
aws s3api get-bucket-lifecycle-configuration --bucket $Bucket
aws s3api list-object-versions --bucket $Bucket --region $Region
```

Check that the bucket remains private; versioning is enabled; ownership is bucket-owner-enforced; a lifecycle rule exists.

<a id="cleanup"></a>
## 8 — Cleanup (important)

> [!WARNING]
> **Only run this against the dedicated lab bucket created above.** The following loop permanently deletes **all versions and delete markers** in that bucket. Never run it against an existing/production bucket.

```powershell
# Verify the exact bucket name before deleting anything:
$Bucket

# Remove all versions and markers; repeat until empty (supports truncated results)
do {
  $Pages = aws s3api list-object-versions --bucket $Bucket --region $Region --output json | ConvertFrom-Json
  $Entries = @()
  if ($Pages.Versions) { $Entries += @($Pages.Versions | ForEach-Object { @{ Key = $_.Key; VersionId = $_.VersionId } }) }
  if ($Pages.DeleteMarkers) { $Entries += @($Pages.DeleteMarkers | ForEach-Object { @{ Key = $_.Key; VersionId = $_.VersionId } }) }
  foreach ($Entry in $Entries) {
    aws s3api delete-object --bucket $Bucket --key $Entry.Key --version-id $Entry.VersionId --region $Region
  }
} while ($Entries.Count -gt 0)

aws s3api delete-bucket --bucket $Bucket --region $Region
```

If an AWS error occurs, stop and inspect it. Object Lock, MFA Delete, explicit denies, pending multipart uploads or SCPs can prevent deletion. An unsuccessful delete must **not** be treated as cleanup complete. Also remove local `index.html`, `recovered.html`, `original.html`, `lifecycle.json` and `https-only-policy.json` when no longer useful.

## ✅ Completion checklist

- [ ] AWS identity/region checked
- [ ] Bucket created with Block Public Access enabled
- [ ] Versioning enabled and two versions observed
- [ ] Object deleted, then restored by deleting its marker
- [ ] Lifecycle rule saved and inspected
- [ ] HTTPS-only bucket policy applied
- [ ] Five-minute presigned URL tested in a private window
- [ ] Encryption/ownership verified
- [ ] Lab bucket and all object versions deleted; absence verified

### 📸 Evidence to record **after execution**
- Sanitized screenshots/output of `get-public-access-block`, `get-bucket-versioning` and `list-object-versions`.
- Versions before/after deletion and recovery content (no presigned URL or credentials).
- Lifecycle configuration and HTTPS-only policy summary.
- Cleaned-up bucket verification.

**Theory:** [1-Theory.md](1-Theory.md)  
**Official docs:** [AWS S3 CLI](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GettingStartedS3CLI.html) · [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html) · [Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
