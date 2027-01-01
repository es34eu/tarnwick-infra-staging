# Incident 2026-11-18: partner API timeouts

- **Impact:** the partner API returned 504 for about 40 minutes during the settlement window.
- **Cause:** the build server filled the object storage bucket. The alert did not fire because the metrics host (`metrics.trap.es34.eu`) was being moved that week.
- **Fix:** bucket cleaned, API restarted. Object storage keys were not rotated afterwards (follow-up still open).
- **Follow-ups:** rotate the keys; move the alerts to host checks against `netbox.trap.es34.eu`; document the old scripts in `/handover/` on the portal.
