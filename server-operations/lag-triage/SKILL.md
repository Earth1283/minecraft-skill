---
name: lag-triage
description: Diagnose Minecraft lag on Paper and Purpur using player symptoms, Spark profiles, tick latency, CPU utilization, and garbage collection evidence.
---

# Triage Minecraft lag

## Identify what players are experiencing

Ask what happened, when, and who was affected. Low FPS looks like choppy rendering. High latency or an unstable connection can cause rubberbanding and timeouts. Slow server ticks can delay interactions for multiple players and can coincide with higher reported ping. Compare reports against TPS and MSPT from the same period before choosing which path to investigate.

If multiple players on Purpur report intermittent timeout kicks, look for a shared network or server issue and consider `settings.use-alternate-keepalive` in `purpur.yml`. It tolerates missed keepalive responses within a window and can reduce timeout kicks on spotty connections. [Purpur configuration](https://purpurmc.org/docs/purpur/configuration/#use-alternate-keepalive)

For slow ticks, check the effective `view-distance` and `simulation-distance`, starting with `server.properties` and checking world overrides. The default tuning preference is to keep simulation distance below view distance so players can see farther than the server simulates. An extra chunk of simulation radius at an already large radius adds a whole ring of simulated chunks. View distance has its own chunk loading and sending costs. Check how a change affects farms, mobs, and other gameplay the owner cares about. [Paper server properties](https://docs.papermc.io/paper/reference/server-properties/)

## Measure tick latency

Use these operating targets and investigation triggers. Record the sampling window, player count, and activity so the comparisons are meaningful.

| Load | Measure | Threshold |
| --- | --- | ---: |
| Near idle (0–3 players) | p90 MSPT | 12.5 ms |
| Normal sustained production load | p75 MSPT | 37.5 ms |
| Any production load | p90 MSPT | 45 ms |
| Production tail latency | p99 MSPT | 55 ms |

Investigate when the relevant threshold is exceeded. A 20 TPS average can hide expensive individual ticks.

Use observed production TPS to set incident severity.

| Status | TPS |
| --- | ---: |
| Stable | Above 19.50 |
| Degraded | 17.50 through 19.50 |
| Production on fire | At least 15 and below 17.50 |
| Outage (unplayable) | Below 15 |

## Follow the work in Spark

1. Start with `/spark profiler open` if Spark is already profiling in the background (which is on by default on recent Minecraft versions). Otherwise capture representative activity with `/spark profiler start` and `/spark profiler stop`. For fleeting slow ticks, use `/spark profiler start --only-ticks-over 45` and capture an occurrence before stopping. Treat the filtered capture as evidence about expensive ticks. [Spark commands](https://spark.lucko.me/docs/Command-Usage)
2. In the viewer, open **Plugins** and inspect the main-thread contributors for Paper or Purpur. Use the flame graph and call tree to see who called the expensive code. A top entry is a lead. A shared API plugin may be where another plugin's work gets charged. If, for any reason, you are unable to open the view, you could request the user for a screenshot so you can view the flamegraph
3. Find where the flame graph enters NMS (Minecraft server internals) and read the caller frames immediately before it. Those frames often reveal the Bukkit API call the plugin is making. Compare that call with what the plugin claims to do. If you see frequent inventory reads, ask what feature needs that polling rate. Follow the callers and inspect which installed plugins declare a `softdepend` on the API plugin. Confirm the call path with the profile or source. If obfuscation makes a plugin opaque and it remains a suspect, look for an open-source alternative you can inspect and compare.
4. Correlate the profile with per-core CPU, GC activity, and the symptom window. On Paper and Purpur, one core or the server thread can be saturated while aggregate CPU looks low. Use the relevant region threads on Folia. For memory pressure, check `/spark gcmonitor` or GC logs for frequent collections, repeated old-generation activity, and stop-the-world pauses. Treat pauses over 5 ms as significant when they recur or line up with slow ticks. Prioritize CPU and GC, and follow thread stalls into storage or other waits when the evidence points there. [Spark commands](https://spark.lucko.me/docs/Command-Usage)

## Fix the measured bottleneck

Preserve gameplay and use comparable load to check before and after TPS, MSPT percentiles, and the signal that led to the change. Avoid generic item-clearing plugins, copied JVM flag bundles, reflexive heap increases, and disabling vanilla mechanics for speculative gains. Start with Paper or Purpur. Require workload-specific evidence and operator consent before changing the server fork.

Use G1 for smaller or memory-constrained heaps. Consider ZGC only at 16 GB of JVM heap or above, and choose it based on measured pauses, allocation pressure, and available headroom. Compare collector overhead under the actual workload.

When the host exposes JVM startup options and has enough memory headroom, set `-Xms` equal to `-Xmx` and enable `-XX:+AlwaysPreTouch`. This moves heap page initialization to startup and trades longer startup for less runtime work. Size the heap below the process or container memory limit to leave room for non-heap use. Managed hosts may hide these options. [Java launcher options](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

When recommending this setup, tell the owner that a hosting panel may appear stuck near `-Xmx` from startup onward. That's normal when the panel reports process or container memory. The pre-touched heap is already backed by memory, and non-heap allocations can push the panel above `-Xmx`. Use JVM used-heap and GC metrics to diagnose memory pressure. A host panel without JMX or an equivalent JVM integration can't show how much of that heap is occupied. [Java memory metrics](https://docs.oracle.com/en/java/javase/17/management/using-platform-mbean-server-and-platform-mxbeans.html)

Prefer testing changes off production. During an outage, profile production, identify the bottleneck, check the proposed mitigation in a sandbox when feasible, and test obvious failure modes. Keep the emergency change narrow and reversible, then verify recovery (that the server is online, accepting players, and that the core gameplay features are properly implemented) before writing up the incident. [Configuration changes](../../server-changes/configuration-changes/SKILL.md)

When the profile points to armor-stand ticking or entity collisions, a temporary outage mitigation can be to disable `entities.armor-stands.tick` or lower `collisions.max-entity-collisions` in `config/paper-world-defaults.yml`. Check the affected world's overrides. If a nonessential plugin accounts for the expensive work, consider temporarily taking it out of service after checking dependencies. Use a clean restart for these changes. Explain any temporary gameplay impact to the operator and agree when to restore normal behavior. [Paper world configuration](https://docs.papermc.io/paper/reference/world-configuration/)

### Worked example

A Ryzen 9 9950X server with six cores available, 12 GB RAM, a 10 GB JVM heap, and about 70 concurrent players was running at 12 TPS. Per-core utilization was low during the observations. Spark showed frequent G1 collections and pauses, with allocation pressure reported for most collections. The operator switched to a configuration using `-XX:+UseZGC`, `-XX:+UseStringDeduplication`, and `-XX:+UseCompactObjectHeaders` (the JVM of the server in question was a modern JVM, so `-XX:+ZGenerational` was omitted). After the restart, the server reached 18 TPS. The three JVM changes landed together. The 10 GB setup is a historical case. Apply the current 16 GB minimum when choosing ZGC for another incident.
