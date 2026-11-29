# Changelog

## 2.1.1 — 2026-11-29

- The app is listed in the module registry: its AppConfig sets `is_volkanos = True`, so django-munin's
  `GET /api/munin/v2/` reports it under the key `pim_export_to_magento_api`. Before, the registry left it out although
  it was installed. Its label there and in the Django admin is "PIM Export to Magento" (was
  "Django_Pim_Export_To_Magento_Api").
