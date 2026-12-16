---
title: TikTok for Business Measurement API
description: "Web pixel, app, and conversion event reporting."
---

# TikTok for Business Measurement API

Web pixel, app, and conversion event reporting. (5 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Report App Events in bulk](operations/app-batch.json) (POST /app/batch/)：Report app events in bulk. *(Permission: `Measurement > Report App Event`)*
- [Report an App Event](operations/app-track.json) (POST /app/track/)：Report a single app event. *(Permission: `Measurement > Report App Event`)*
- [Report App, Web, Offline, or CRM Events](operations/event-track.json) (POST /event/track/)：Report a single App, Web, or Offline event, or multiple App, Web, or Offline events in batch. *(Permission: `Measurement > Report Conversion Event`)*
- [Report Web Events in bulk](operations/pixel-batch.json) (POST /pixel/batch/)：Report pixel events in bulk. *(Permission: `Measurement > Report Pixel Event`)*
- [Report a Web Event](operations/pixel-track.json) (POST /pixel/track/)：Report a single pixel event. *(Permission: `Measurement > Report Pixel Event`)*
