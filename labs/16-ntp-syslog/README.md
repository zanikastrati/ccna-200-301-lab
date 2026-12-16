# Lab 17 — NTP Time Synchronization & Syslog Logging

## Problem Solved (Plain Analogy)
When troubleshooting across Edge-Router, Dist-Switch-1, and Dist-Switch-2, unsynchronized clocks or missing log timestamps make it difficult to correlate events accurately. Lab 17 sets up NTP time alignment, manual clock synchronization where Packet Tracer NTP state lags, and log timestamping/buffering.

## Theory & Command Breakdown
- ntp master 3: Sets Edge-Router as a lab NTP source at stratum 3 (127.127.1.1).
- ntp server 10.0.0.2 / ntp server 10.0.1.2: Configures switches to query Edge-Router for NTP time.
- clock timezone UTC 0 0 / clock timezone CET 1 0 & clock set HH:MM:SS DD Mon YYYY: Configures timezone offset and sets the clock in privileged EXEC (#) mode.
- service timestamps log datetime msec & logging buffered 16384: Adds date/time/milliseconds to log messages and buffers logs in RAM for sh logging.

## Verified Topology & Lab Credentials
- Edge-Router (10.0.0.2/30, 10.0.1.2/30, 8.8.8.1/24): enable secret = EdgeLab#2026 | username admin (priv 15) = EdgeAdmin#2026.
- Dist-Switch-1: enable secret = Dsw1Lab#2026 | username admin (priv 15) = Dsw1Admin#2026.
- Dist-Switch-2: enable secret = Dsw2Lab#2026 | username admin (priv 15) = Dsw2Admin#2026.

## Configuration & Verification
- Edge-Router: en -> conf t -> service timestamps log datetime msec -> clock timezone UTC 0 0 -> ntp master 3 -> logging buffered 16384 -> logging console -> exit -> clock set 00:21:00 15 Dec 2026 -> sh clock -> wr.
- Dist-Switch-1 & Dist-Switch-2: en -> conf t -> service timestamps log datetime msec -> clock timezone UTC 0 0 -> ntp server 10.0.0.2 -> ntp server 10.0.1.2 -> logging buffered 16384 -> exit -> clock set 00:21:00 15 Dec 2026 -> sh ntp associations -> sh ntp status -> sh clock -> wr.
- Observed Result: Dist-Switch-2 shows ~10.0.1.2 at stratum 3 with reach = 360 in sh ntp associations, while sh ntp status in Packet Tracer can still show stratum 16 (unsynchronized).

## Tricks & Quick Recall
1. Packet Tracer reach vs. sh ntp status: Active reach (177, 360) and stratum 3 in sh ntp associations can appear alongside stratum 16 in sh ntp status in Packet Tracer.
2. Use clock set + wr in (#) Mode: Set the clock at privileged EXEC (#) and save with wr so date/time persists.
3. Timezone Offset Matters: UTC 0 0 shows the exact clock set value, whereas CET 1 0 adds +1 hour.
4. Association Flags (~, +, *): ~ = configured, + = candidate, * = active sys.peer.
5. Keep Log Syntax Minimal in Packet Tracer: Use service timestamps log datetime msec and logging buffered 16384.

## Full CLI Configuration
### Edge-Router (enable secret: EdgeLab#2026 | admin priv 15: EdgeAdmin#2026)
```cisco
en
conf t
service timestamps log datetime msec
clock timezone UTC 0 0
ntp master 3
logging buffered 16384
logging console
exit
clock set 00:21:00 15 Dec 2026
sh clock
wr
```

### Dist-Switch-1 (enable secret: Dsw1Lab#2026 | admin priv 15: Dsw1Admin#2026)
```cisco
en
conf t
service timestamps log datetime msec
clock timezone UTC 0 0
ntp server 10.0.0.2
ntp server 10.0.1.2
logging buffered 16384
exit
clock set 00:21:00 15 Dec 2026
sh ntp associations
sh ntp status
sh clock
wr
```

### Dist-Switch-2 (enable secret: Dsw2Lab#2026 | admin priv 15: Dsw2Admin#2026)
```cisco
en
conf t
service timestamps log datetime msec
clock timezone UTC 0 0
ntp server 10.0.0.2
ntp server 10.0.1.2
logging buffered 16384
exit
clock set 00:21:00 15 Dec 2026
sh ntp associations
sh ntp status
sh clock
wr
```
