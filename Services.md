```mermaid
flowchart TD
    ds-frontend-->|requires content from|ds-wagtail
    ds-catalogue-->|requires content from|ds-wagtail
    wa-frontend-->|requires content from|ds-wagtail
    ds-wagtail-->|requires record details from|Rosetta
    ds-catalogue-->|requires record details from|Rosetta
    ds-request-service-record-->|adds files to|S3-RAMSR
    ds-request-service-record-->|posts requests to|dynamics-email["Microsoft Dynamics email inbox"]
    beot["Backend office tool"]-->|loads files from|S3-RAMSR
    ds-frontend-->|requires CSS and JS from|ds-frontend-enrichment
    ds-catalogue-->|requires CSS and JS from|ds-frontend-enrichment

    click ds-frontend-enrichment "https://github.com/nationalarchives/ds-frontend-enrichment"
    click ds-frontend "https://github.com/nationalarchives/ds-frontend"
    click ds-catalogue "https://github.com/nationalarchives/ds-catalogue"
    click ds-wagtail "https://github.com/nationalarchives/ds-wagtail"
    click wa-frontend "https://github.com/nationalarchives/wa-frontend"
    click ds-request-service-record "https://github.com/nationalarchives/ds-request-service-record"
```