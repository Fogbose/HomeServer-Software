# Independent modules

| Repository | Owns |
| --- | --- |
| [HomeServer](https://github.com/Fogbose/HomeServer) | Host/Compose, persistence, backups, private ingress, media and Talk infrastructure |
| [HomeServer-Software](https://github.com/Fogbose/HomeServer-Software) | Maison, App Store selections and client setup |
| [HomeServer-Monitoring](https://github.com/Fogbose/HomeServer-Monitoring) | Monitoring architecture, local admin console, probes, maintenance guards and experimental SSO |

Maison remains an ordinary Nextcloud app: it consumes the current user's
Nextcloud session and permissions. It does not inherit root privileges from
Cockpit or authenticate separate monitoring applications. Family access should
not grant administration access.

The catalogue remains the recorded application baseline, not a latest-version
lock or a bulk-update instruction. This source-code split does not install,
upgrade, stop, migrate or remove any app or data from a live deployment.

The monitoring SSO lab uses a dedicated administration origin and MFA. Cockpit
keeps system authentication/elevation. Matching password values are not shared
identity synchronization. The prototype's production preparation is unfinished;
its source publication does not imply a successful live cutover.
