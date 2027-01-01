# Handover (staging)

Written by the outgoing admin, short version.

- Staging is a copy of the partner platform, with fake customers. Nothing here touches production.
- The metrics host is open inside the network only; I left the address in case you need it from a laptop: `metrics.trap.es34.eu`.
- The inventory at `netbox.trap.es34.eu` lists every host. Start there if something is missing.
- Partner keys: the guest key is on the partner portal, under the API section. The real ones are in the vault, ask ops.
- Old scripts are in `/handover/` on the portal. They still work, more or less.
- Known issues: build server is slow on Mondays; object storage keys were not rotated after the last audit.
