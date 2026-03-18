## Key

```mermaid
flowchart LR
    Service
    a[(Storage)]
    b{{Service/resource out of scope for tests}}
```

## Services

```mermaid
---
config:
  flowchart:
    curve: bumpX
---
flowchart LR
    aws-ses{{AWS SES}}
    s3-ramsr[(S3)]
    doapi{{Delivery options API}}
    boiv[Back-office image viewer]
    rosetta{{Rosetta}}
    discovery{{Discovery}}
    mod-copying[MoD copying app]
    rcapi{{Record copying API}}
    govukpay{{GOV.UK Pay}}

    ds-frontend & ds-catalogue & wa-frontend-->|requires content from|ds-wagtail
    ds-wagtail & ds-catalogue-->|requires record details from|rosetta
    ds-request-service-record-->|adds files to|s3-ramsr
    ds-request-service-record-->|sends an email to Dynamics with|aws-ses
    ds-request-service-record-->|requires countries list and delivery cost|rcapi
    ds-request-service-record-->|creates payments with|govukpay
    govukpay-->|redirects successful payments to|ds-request-service-record
    mod-copying-->|creates second payments with|ds-request-service-record
    boiv-->|loads files from|s3-ramsr
    ds-frontend & ds-catalogue & ds-service-status & ds-forms & ds-sitemap-search-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue & discovery-->|requires content from|doapi
    ds-sitemap-search-->|scans sitemap of|ds-frontend & ds-request-service-record & ds-forms
    ds-feedback
    ds-frontend & ds-hospital-records-->|links to|discovery
    ds-frontend & ds-hospital-records-->|links to|ds-catalogue
    ds-service-status

    click ds-frontend-enrichment "https://github.com/nationalarchives/ds-frontend-enrichment"
    click ds-frontend "https://github.com/nationalarchives/ds-frontend"
    click ds-forms "https://github.com/nationalarchives/ds-forms"
    click ds-feedback "https://github.com/nationalarchives/ds-feedback"
    click ds-hospital-records "https://github.com/nationalarchives/ds-hospital-records"
    click ds-service-status "https://github.com/nationalarchives/ds-service-status"
    click ds-sitemap-search "https://github.com/nationalarchives/ds-sitemap-search"
    click ds-catalogue "https://github.com/nationalarchives/ds-catalogue"
    click ds-wagtail "https://github.com/nationalarchives/ds-wagtail"
    click wa-frontend "https://github.com/nationalarchives/wa-frontend"
    click ds-request-service-record "https://github.com/nationalarchives/ds-request-service-record"
```