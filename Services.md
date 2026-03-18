```mermaid
flowchart LR
    dynamics-email[\Microsoft Dynamics email inbox/]
    S3-RAMSR[(S3)]
    doapi[Delivery options API]
    beot[Backend office tool]

    ds-frontend-->|requires content from|ds-wagtail
    ds-catalogue-->|requires content from|ds-wagtail
    wa-frontend-->|requires content from|ds-wagtail
    ds-wagtail-->|requires record details from|Rosetta
    ds-catalogue-->|requires record details from|Rosetta
    ds-request-service-record-->|adds files to|S3-RAMSR
    ds-request-service-record-->|posts requests to|dynamics-email
    beot-->|loads files from|S3-RAMSR
    ds-frontend-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue-->|requires content from|doapi
    Discovery-->|requires content from|doapi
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