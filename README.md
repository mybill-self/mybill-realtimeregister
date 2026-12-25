# Realtime Register for MyBill

Dutch wholesale registrar with 1,500+ extensions. Availability checks, register, transfer, renew, nameservers, registrar lock, ID protection, EPP codes and TLD pricing through the Realtime Register REST API.

This is the official Realtime Register domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Realtime Register website: https://www.realtimeregister.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Import TLD pricing

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Realtime Register** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Realtime Register credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Customer Handle | text | Yes |
| API Key | password | Yes |
| Price list currency | select | No |

- **Customer Handle** — Your Realtime Register customer handle, shown in the portal under Account details.
- **API Key** — Portal → profile → API keys. Turn on Test Mode to use the OTE environment with an OTE key.
- **Price list currency** — Currency used when importing TLD pricing.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-realtimeregister/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
