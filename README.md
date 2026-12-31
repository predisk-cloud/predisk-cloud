## Hi, I'm Arayik 👋

I'm the founder of [Predisk](https://predisk.com/en/), cloud storage with an S3-compatible API for server and database backups.

- **Works with your tools:** rclone, restic, the AWS CLI and other S3 clients
- **Object Lock:** protected backups can't be deleted or changed before their date, even with a stolen access key
- **One quota:** S3 and the regular file drive share the storage of your plan. S3 is included in Pro and higher plans

### Quick start with rclone

```ini
[predisk]
type = s3
provider = Other
access_key_id = YOUR_KEY
secret_access_key = YOUR_SECRET
endpoint = https://s3.predisk.com
region = auto
force_path_style = true
acl = private
```

### Links

[S3 docs](https://predisk.com/en/docs/s3) · [Pricing](https://predisk.com/en/pricing) · [Blog](https://predisk.com/en/blog)

Found a security issue? Write to security@predisk.com.
