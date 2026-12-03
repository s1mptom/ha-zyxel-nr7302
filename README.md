# ha-zyxel-nr7302

<img src="resources/logo.png" alt="Zyxel Logo" width="128"/>

__Home Assistant integration for the Zyxel NR7302 5G CPE__ — cellular telemetry (carrier
aggregation, per-band signal, NSA, neighbour cells) and SMS sending.

Fork of [zulufoxtrot/ha-zyxel](https://github.com/zulufoxtrot/ha-zyxel) (unmaintained since 2025),
reworked for the NR7302. The integration domain stays `ha_zyxel`, so it replaces the upstream one in
place: existing entities and history are kept. Other Zyxel 5G/LTE CPEs with the same DAL API
(`cellwan_status`) will probably work, but only the NR7302 is tested.

<img src="resources/screenshot.png" alt="Screenshot" />

## What differs from upstream

- **One request per poll.** Only `cellwan_status` is fetched (upstream polls 8 endpoints and creates
  ~500 never-available sensors).
- **One reusable session.** No login per poll: the CPE has a small global session pool, and leaked
  logins lock out every account until a power cycle. On a 401 it logs in again once.
- **Timeouts.** Every request has a 5 s connect / 10 s read timeout, and a failed poll backs off to
  60 s. Without a timeout a stalled modem left hung sockets behind, and the CPE then refused new
  connections from that address (its web UI went down too).
- **Carrier aggregation:**
  - `Zyxel Carriers`: state like `B1+B3+B7+B32+n78` (a band aggregated twice shows as `n78×2`), the
    carrier list and LTE/NR/total bandwidth in attributes. Built from a single response, so it never
    lags.
  - Per-band sensors `Zyxel <band> RSRP/RSRQ/SINR/Bandwidth` (`B3`, `n78`, `n78 #2`, …). Signal is
    `unavailable` while the band is not aggregated; bandwidth is then `0`.
  - Fixed slots **SCC1–SCC4**, NSA (5G anchor) fields, neighbour cells (count, details in attributes).
  - Modem placeholder values (RSRP `0`/`-44`/`-140`, SINR `-327`/`-3276`, …) are reported as empty,
    not as measurements.
- **SMS:** `ha_zyxel.send_sms` service (`number`, `message`), UCS2, up to 7 segments (469 chars).
- Signal sensors have `state_class: measurement`, so HA keeps long-term statistics.

The only write actions are the reboot button and `send_sms`. A band scan (`qscan`) is never
triggered: it drops the WAN for 30–60 s.

## Installation

The modem must be reachable from Home Assistant.

- **HACS / Marketplace:** add `https://github.com/s1mptom/ha-zyxel-nr7302` as a custom integration
  repository, install, restart HA.
- **Manually:** copy `custom_components/ha_zyxel` into HA's `custom_components/` and restart HA.

Then **Settings → Devices & Services → Add Integration → Zyxel NR7302**: host `https://192.168.1.1`
(with the scheme), admin username and password.

## Poll interval

**Settings → Devices & Services → Zyxel NR7302 → Configure.** Range 1–300 s, default 10 s. The
modem's `cellwan_status` payload changes roughly every 10–12 s, so polling faster mostly repeats
values. A change applies immediately, without logging in again.

## Credits

Upstream integration by [zulufoxtrot](https://github.com/zulufoxtrot/ha-zyxel); modem access via the
[nr7101 library](https://github.com/pkorpine/nr7101) by pkorpine.
