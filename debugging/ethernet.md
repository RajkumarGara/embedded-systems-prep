# Ethernet

## 1. Link never establishes
- **Issue:** No link LED or /sys/class/net reports no carrier.
- **Debug:** Check cable/termination, link LEDs, speed/duplex settings, PHY reset/clock/MDIO, and MAC/PHY link state.
- **Cause:** Cable/connector, PHY strap, reset/clock, or MAC/PHY interface mismatch is preventing negotiation.
- **Fix:** Repair the physical link and configure a matching MAC/PHY interface, reset state, and reference clock.
- **Prevent:** Add PHY register/link checks to startup and board bring-up tests.

## 2. Link is up but packets are lost
- **Issue:** Ping or application traffic has errors or stalls.
- **Debug:** Compare link counters, PHY counters, MAC counters, cable test, speed/duplex, and socket/driver logs.
- **Cause:** Duplex mismatch, bad cable/connector, queue/ring overflow, or checksum/offload defects are dropping frames.
- **Fix:** Match duplex and speed, replace cable, tune rings, and verify or disable offload in a controlled test.
- **Prevent:** Monitor link/MAC counters and test sustained traffic after PHY/driver updates.

## 3. PHY link is up but IP is unavailable
- **Issue:** Physical link works but DHCP, address, routing, or DNS fails.
- **Debug:** Inspect interface state, address, route, DHCP logs, ARP/NDP, and switch/VLAN configuration.
- **Cause:** Network configuration, VLAN, DHCP, or default route is incorrect rather than physical PHY failure.
- **Fix:** Correct interface/address/VLAN/DHCP data and validate the route and gateway.
- **Prevent:** Run network configuration validation and fallback addressing at startup.

## 4. Link works but latency spikes
- **Issue:** Packets arrive with variable delay or timeout under load.
- **Debug:** Timestamp TX/RX, compare interrupt/polling, queues, CPU load, and switch port counters.
- **Cause:** Queue backlog, interrupt contention, energy policy, or switch congestion is delaying frames.
- **Fix:** Tune buffers and interrupt affinity, isolate traffic, and remove CPU or switch bottlenecks.
- **Prevent:** Load-test latency, packet loss, and CPU use with the final topology.

## 5. PHY reports link but data negotiation remains unstable
- **Issue:** Link repeatedly re-negotiates or MAC and PHY show conflicting speed/duplex state.
- **Debug:** Capture MAC/PHY MII status, link advertisements, speed/duplex counters, and PHY reset/strap state.
- **Cause:** Mismatched interface mode, forced MAC speed, PHY strap, or an unstable cable/PHY reset loop is inconsistent with negotiation.
- **Fix:** Either auto-negotiate both ends or force matching speed/duplex/interface settings and remove reset/power jitter.
- **Prevent:** Log link transition and speed/duplex and regression-test cable/PHY restart combinations.

## 6. Packet loss correlates with CPU or interrupt load
- **Issue:** Frames drop only under burst traffic or mixed system activity.
- **Debug:** Correlate RX/TX ring and transfer descriptors, interrupt count, CPU affinity, queue depth, and packet counters.
- **Cause:** Ring/queue draining or interrupt policy is saturated, or a lock/cache bottleneck delays the receive path.
- **Fix:** Increase rings only within memory budget, tune interrupt coalescing/polling, isolate CPU affinity, and shed or prioritize traffic deliberately.
- **Prevent:** Soak-test sustained burst traffic and alert on ring, receive-drop, and retransmission high-water marks.

## 7. VLAN or multicast traffic is filtered unexpectedly
- **Issue:** Unicast works while tagged, broadcast, or multicast traffic is missing.
- **Debug:** Capture frames at MAC/PHY and switch ports; compare VLAN, multicast, FDB, filters, and offload configuration.
- **Cause:** Switch/tag or MAC filter configuration excludes frames; driver software or hardware offload can also block the wrong packets.
- **Fix:** Match VLAN membership/tagging and multicast groups, correct MAC filters, and validate receive checksum/filter offloads.
- **Prevent:** Test the final VLAN/multicast matrix and retain packet-capture counters for filtered frames.
