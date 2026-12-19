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

## Diagnostic sequence and command reference

| Investigation stage | Action | Rationale |
|---|---|---|
| Baseline | Compared desktop and mobile throughput | Distinguished endpoint-specific symptoms from a universally slow service |
| Wireless inspection | Reviewed adapter, driver, band, channel and link rate | Identified potential physical/link-layer constraints |
| Driver and radio changes | Updated driver and changed band/channel | Evaluated endpoint software and radio configuration |
| IP configuration | Reviewed addressing and renewed DHCP | Checked network-layer configuration |
| Connectivity | Performed ping tests | Assessed basic reachability independently of throughput |
| Wired isolation | Connected Ethernet and disabled Wi-Fi | Reduced ambiguity about the active interface |
| Bridge removal | Removed unnecessary network bridge | Simplified interface topology |
| Retest | Observed improved wired performance | Established improvement without proving a single cause |

The record confirms IP configuration inspection, DHCP renewal and ping testing. Exact historical command arguments and complete outputs were not retained. Representative Windows commands for reproducing the diagnostics are:

```powershell
ipconfig /all
ipconfig /release
ipconfig /renew
netsh wlan show interfaces
Get-NetAdapter | Select-Object Name,Status,LinkSpeed
Get-NetIPConfiguration
ping <default-gateway>
```

The gateway placeholder represents the actual gateway discovered from IP configuration. The netsh and PowerShell examples are supplementary reproduction references, not verified historical execution. DHCP release temporarily interrupts connectivity; adapter changes require a local or otherwise resilient management path.

## Diagnostic rationale

The low wireless link rate was consistent with a wireless throughput constraint. The wired result near 94 Mbps also suggested a possible 100 Mbps Ethernet negotiation bottleneck, but negotiated Ethernet speed was not captured in the available record. Neither observation establishes the sole cause of the intermittent degradation.

## Outcome and limitations

Wired performance subsequently improved, but a final measured throughput and controlled before/after test are unavailable. I therefore classify this incident as partially validated rather than conclusively resolved.

## Follow-up validation

Outstanding evidence includes Ethernet negotiated speed, cable and port isolation, repeatable local throughput measurements, packet loss and latency under load, and comparable wired/wireless Internet tests.

## Technical competencies

Endpoint network troubleshooting, wireless link analysis, driver management, DHCP renewal, interface isolation and evidence-based root cause analysis.
