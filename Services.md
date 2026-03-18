## Key

```mermaid
flowchart LR
    Service
    a[(Storage)]
    b{{"External service/resource (out of scope for tests)"}}
```

## Services

```mermaid
flowchart LR
    aws-ses{{AWS SES}}
    dynamics-email{{Microsoft Dynamics email inbox}}
    s3-ramsr[(S3)]
    doapi{{Delivery options API}}
    boiv[Back-office Image Viewer]
    rosetta{{Rosetta}}
    discovery[Discovery]
    mod-copying[MOD Copying app]
    rcapi{{Record Copying API}}

    ds-frontend-->|requires content from|ds-wagtail
    ds-catalogue-->|requires content from|ds-wagtail
    wa-frontend-->|requires content from|ds-wagtail
    ds-wagtail-->|requires record details from|rosetta
    ds-catalogue-->|requires record details from|rosetta
    ds-request-service-record-->|adds files to|s3-ramsr
    ds-request-service-record-->|sends an email to Dynamics with|aws-ses
    ds-request-service-record-->|requires countries list and delivery cost|rcapi
    ds-request-service-record-->|sends response for completed second payments|mod-copying
    mod-copying-->|sends request to create second payments|ds-request-service-record
    boiv-->|loads files from|s3-ramsr
    ds-frontend-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue-->|requires content from|doapi
    discovery-->|requires content from|doapi
    ds-sitemap-search-->|scans sitemap of|ds-frontend
    ds-sitemap-search-->|scans sitemap of|ds-request-service-record
    ds-sitemap-search-->|scans sitemap of|ds-forms
    ds-feedback
    ds-hospital-records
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