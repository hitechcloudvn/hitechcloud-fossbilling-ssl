<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud SSL Certificates for FOSSBilling: A FOSSBilling product type that delivers HiTechCloud SSL Certificates on activation"></p>

# HiTechCloud SSL Certificates for FOSSBilling

**English** · [Tiếng Việt](README.vi.md)

FOSSBilling module `Servicehitechcloudssl` that adds a product type for HiTechCloud Sectigo and other SSL certificates. Your customers order and pay in FOSSBilling; the module orders the service on your [my.hitechcloud.vn](https://my.hitechcloud.vn) account through the public User API and pays it from your credit. The shared code of [hitechcloud-fossbilling-core](https://github.com/hitechcloudvn/hitechcloud-fossbilling-core) ships inside the release zip.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-fossbilling-ssl-en.pptx), [PDF](docs/presentation/hitechcloud-fossbilling-ssl-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the FOSSBilling module does: Order on activation; Certificate details; Renewal; Product import; Explicit suspension; Cancel and delete"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Order activated → Order sent → Credit payment → Certificate ordered"></p>

## Requirements

FOSSBilling 0.8.x, PHP 8.3+, a my.hitechcloud.vn account with a personal access token (`hbuat_…`) and enough account credit.

## Install

1. Download `hitechcloud-fossbilling-ssl-vX.Y.Z.zip` from [Releases](https://github.com/hitechcloudvn/hitechcloud-fossbilling-ssl/releases) and extract it into FOSSBilling's `modules/` directory (you get `modules/Servicehitechcloudssl/`, dependencies included).
2. Admin → Extensions → activate **HiTechCloud SSL Certificates**.
3. Open its settings: environment (start with **OTE sandbox**), token, *pay upstream invoices from account credit*, markup.
4. Click **Test connection**, then **Import products** (they are created disabled so you can review names and prices).
5. For each product, tab *Configuration*: HiTechCloud product id (filled by the import), suspension mode, cancellation mode, optional config options JSON (for example the OS image: `{"3656": {"21223": 1}}`, ids from `GET /order/{product_id}`).

## Function mapping

| FOSSBilling | HiTechCloud User API |
|---|---|
| Order activation (`create` + `activate`) | `POST /order/{product_id}` with cycle, hostname/domain and config options, then `POST /invoice/{id}/credit`. The upstream service id is stored; a retry only pays the open invoice again, it never orders twice. |
| Renewal (`renew`) | `POST /service/{id}/renew` + credit payment; unpaid → renewal fails with the reason |
| Suspend / unsuspend | Not available in the User API: the module **fails** the action unless the product is set to "local only" suspension (the upstream service then keeps running and is billed). |
| Cancel | `POST /service/{id}/cancel` at end of period (default) or immediately (product setting) |
| Uncancel | Not in the User API → fails with an explanation |
| Delete order | Terminates upstream (`immediate=true`) unless already cancelled, then removes the local record |
| Change package | Admin API `admin/servicehitechcloudssl/change_package` → `POST /service/{id}/upgrade` (FOSSBilling has no upgrade hook) |
| Client area | Service details |
| Test connection | `GET /details` |
| Product import | `admin/servicehitechcloudssl/import`: products of the group with marked-up prices (1M/3M/6M/1Y/2Y/3Y) |

## Limitations

- Suspension, uncancel and package changes depend on what the User API offers; unsupported actions **fail with a clear message** instead of pretending to succeed.
- The upstream service is billed to your HiTechCloud account from the moment it is created, independently of your customer's payment.
- On OTE, writes are simulated and some endpoints (VM power, upgrade options) answer `501 ote_not_simulated`.

## Tested

This module was **not** installed in FOSSBilling against OTE; it is generated from the same core as the Cloud Server module, which was. The engine calls it makes were run on OTE (27/12/2026, sandbox account): order of product 1698 + credit payment, service details, renewal + credit payment, suspension refused with the documented error, cancellation at end of period.

CI runs the shared lifecycle test-suite of the core against this module with a mock HTTP handler (no network).

## License

MIT

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
