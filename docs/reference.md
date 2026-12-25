# Realtime Register integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `realtimeregister`
- Class: `Modules\DomainProviders\RealtimeRegister\RealtimeRegisterRegistrar`
- Installed path: `modules/domain_providers/realtimeregister/RealtimeRegisterRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `pricing` — import TLD pricing

## Settings

- `customer` (text), required — Customer Handle. Your Realtime Register customer handle, shown in the portal under Account details.
- `api_key` (password), required — API Key. Portal → profile → API keys. Turn on Test Mode to use the OTE environment with an OTE key.
- `currency` (select) — Price list currency. Currency used when importing TLD pricing.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
