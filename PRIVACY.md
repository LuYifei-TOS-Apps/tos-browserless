# Browserless on TOS privacy policy

The NAS administrator operates the service and controls its network, credentials, logs, and Docker storage.

## Processing and storage

Browserless processes HTML, page addresses, scripts and browser settings submitted by clients. A browser session can receive page resources and authentication data and return images, documents, and browser output. Chromium uses temporary local browser data for sessions. The Docker volume mounted at `/home/blessuser` retains the local API token and can contain browser-user files. Logs can record operational information about requests or sessions, so protect them and remove credentials before sharing them.

## Sharing and external services

The API binds to the NAS loopback interface by default. When an authorized client requests an external page or supplies HTML with remote resources, Chromium makes the relevant network requests and gives those sites the information necessary to serve the requests. Installation and updates can contact the TOS platform, GitHub Releases, and the GitHub Container Registry to retrieve the package and image. Configure a trusted proxy if you need access from other devices.

## Retention and data requests

The NAS administrator manages the Docker volume, logs, backups and access. Clients manage outputs they save. Stop the service before removing its volume, and verify the TOS data options when uninstalling. For packaging support, use this repository's issue tracker and exclude private page contents, addresses, logs and API tokens.
