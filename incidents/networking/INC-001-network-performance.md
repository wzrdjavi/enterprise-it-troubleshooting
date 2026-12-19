# INC-001 — Network Performance Degradation

**Date:** December 14–15, 2026  
**Environment:** Personal Windows 11 endpoint and residential gigabit Internet service  
**Status:** Improvement observed; definitive root cause and final throughput not established.

## Impact

I investigated inconsistent throughput on my desktop and gaming connectivity issues. A mobile device achieved substantially higher download throughput than the desktop, indicating that the service could deliver higher speeds under at least some conditions.

## Observations

| Measurement | Observed result |
|---|---|
| Desktop initial speed test | Approximately 374 Mbps down / 40 Mbps up |
| Mobile speed test | Approximately 592 Mbps down / 51 Mbps up |
| Desktop wired test | 93.7 Mbps down / 39.2 Mbps up; 12 ms latency |
| Additional degraded test | 11.1 Mbps down / 0.1 Mbps up |
| Wireless adapter | Intel AC3168; driver 19.51.50.2 observed |
| Initial wireless association | 802.11n, 2.4 GHz, channel 6, 72.2 Mbps link rate |

Measurements were taken at different times and are not controlled simultaneous comparisons.

## Investigation and remediation

I compared endpoint performance, inspected wireless association parameters, updated the wireless driver, changed wireless band and channel, reviewed IP configuration, renewed DHCP addressing and performed connectivity tests. I also isolated the wired path by disabling Wi-Fi and removed an unnecessary network bridge during troubleshooting.

## Diagnostic rationale

The low wireless link rate was consistent with a wireless throughput constraint. The wired result near 94 Mbps also suggested a possible 100 Mbps Ethernet negotiation bottleneck, but negotiated Ethernet speed was not captured in the available record. Neither observation establishes the sole cause of the intermittent degradation.

## Outcome and limitations

Wired performance subsequently improved, but a final measured throughput and controlled before/after test are unavailable. I therefore classify this incident as partially validated rather than conclusively resolved.

## Follow-up validation

Outstanding evidence includes Ethernet negotiated speed, cable and port isolation, repeatable local throughput measurements, packet loss and latency under load, and comparable wired/wireless Internet tests.

## Technical competencies

Endpoint network troubleshooting, wireless link analysis, driver management, DHCP renewal, interface isolation and evidence-based root cause analysis.
