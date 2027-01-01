# tarnwick-infra-staging

Staging notes for the Tarnwick Freight partner platform. Internal, kept here until the wiki move is finished.

## Where things are

| What | Address |
| --- | --- |
| Partner API (staging) | https://api.trap.es34.eu/v1/status |
| Metrics | https://metrics.trap.es34.eu |
| Network inventory | https://netbox.trap.es34.eu |
| Partner portal | https://www.trap.es34.eu |

The API answers `/v1/status` without a key. Everything else wants the partner key; see `config/staging.env.example`
and the handover note.

## Quick check

```sh
curl -s https://api.trap.es34.eu/v1/status
```

## TODO

- [ ] move these notes to the wiki
- [ ] rotate the staging keys after the handover (see HANDOVER.md)
- [ ] remove this repo once the wiki has everything
