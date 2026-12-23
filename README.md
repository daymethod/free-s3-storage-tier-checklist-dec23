# Free S3 Storage Tier Checklist — Dec 23

Before a project depends on a free S3-compatible bucket, check:

- Included storage GB and egress/bandwidth caps or charges
- PUT/GET request counts and maximum object size
- Real S3 API compatibility with your SDK or backup tool
- Public vs private buckets and CDN in front
- Versioning and lifecycle rules, region choice
- Export/migration path you have actually tested
- Quota-end behaviour: pause, bill, or delete?

Daily free-tier checklists are shared on Telegram: https://t.me/day_method
