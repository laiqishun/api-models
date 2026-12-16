---
title: Audiences
description: "Amazon Ads API v1 group for Audiences and Audience Categories operations across Sponsored Ads and Amazon DSP."
---

# API List
- [QueryAudienceCategory](operations/QueryAudienceCategory.json) (POST /adsApi/v1/query/audienceCategories)：Browse the audience taxonomy. Returns child category nodes beneath a given `categoryPath`, each with the count of available audiences for the requested `adProduct`.
- [QueryAudience](operations/QueryAudience.json) (POST /adsApi/v1/query/audiences)：Search and list audiences for an advertiser with filters (ad product, category, name, status, country) and pagination.
- [RetrieveAudience](operations/RetrieveAudience.json) (POST /adsApi/v1/retrieve/audiences)：Retrieve audience details in bulk by audience IDs (`207 Multi-Status`).
- [CreateAudience](operations/CreateAudience.json) (POST /adsApi/v1/create/audiences)：Create audiences with the specified configuration (e.g., AMC query, lookalike, behavioral, combined, event-based; `207 Multi-Status`).
- [UpdateAudience](operations/UpdateAudience.json) (POST /adsApi/v1/update/audiences)：Update mutable fields (name, description, query configuration) of one or more audiences (`207 Multi-Status`).
- [DeleteAudience](operations/DeleteAudience.json) (POST /adsApi/v1/delete/audiences)：Transition specified audiences to `DELETED` status (irreversible; `207 Multi-Status`).
