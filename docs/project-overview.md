# Project Overview

## Background

The project documents an asset management implementation for the Electronic Section of the National Water Supply and Drainage Board (NWSDB). The section maintains electronic and IT equipment and needs a structured way to register assets, identify their locations, track allocations and retain maintenance information.

## Platform and deployment

The implementation uses Snipe-IT as the asset management platform. The deployment environment documented in this project includes Ubuntu Server, Docker Engine, Docker Compose and MariaDB.

Record exact installed versions and configuration details only after verifying them on the target server. Never include credentials or private network information.

## Operational planning assumptions

The initial capacity planning target discussed for the deployment is:

| Parameter | Planning target |
|---|---:|
| Offices | 3 |
| Users | Approximately 30 |
| Assets | Approximately 1,000 |
| Usage | Moderate |

These are planning assumptions, not verified live usage statistics.

## Functional scope

- Asset registration and categorization
- User and asset allocation tracking
- Location tracking
- QR-based asset identification
- Maintenance record keeping
- Asset lifecycle monitoring
- Reporting and operational visibility

Mark each function as implemented, in progress or planned after checking the deployed system.

## Infrastructure

The server environment documented during project preparation includes an HPE ProLiant ML30 Gen10 running Ubuntu Server. Docker is used to run the application services.

## Future improvements

Potential enhancements include advanced asset filtering, richer hardware specifications, maintenance workflows, customized dashboards, reporting and QR label process improvements.
