# notifications-api

Email and webhook fan-out for order and shipment events. Part of Fabrikam Trade.

Consumes the Contoso Platform SDK (`Contoso.Platform.Sdk`, pinned at 1.4.2 — see
`packages/`) for service identity and outbound HTTP conventions.

## Build

CI builds the image; there is no local-SDK workflow.

    docker build -f src/Fabrikam.Notifications.Api/Dockerfile -t fabrikam-notifications-api .

## Endpoints

| Path | |
|---|---|
| `/` | service descriptor |
| `/healthz` | liveness |

---

*Fabrikam is a fictional company. This repository is part of a deliberately
vulnerable, synthetic demo environment built for the
[Burndown Security](https://www.youtube.com/@burndownsecurity) YouTube channel.
Nothing here is production software — do not deploy it.*
