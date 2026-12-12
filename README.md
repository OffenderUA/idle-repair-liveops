# idle-repair-liveops

LiveOps-конфіг для гри **Idle Gadget Repair Tycoon** (iOS).

Містить **лише дані балансу** (JSON), не код. Застосунок (білд ≥ `min_app_build`)
тягне `remote_config.json` через CDN jsDelivr при старті й перекриває ним вшиті
конфіги. Застосовується на наступному старті. Приватного коду гри тут немає.

- `remote_config.json` — envelope: `schema`, `min_app_build`, `configs` (ім'я_файлу → вміст).
- Секція в `configs` **повністю** замінює відповідний вшитий конфіг.
- Будь-яка помилка/битий JSON у застосунку → тихо лишається вшитий дефолт.

CDN: `https://cdn.jsdelivr.net/gh/OffenderUA/idle-repair-liveops@main/remote_config.json`
