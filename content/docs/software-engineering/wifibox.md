+++
title = "Wi-Fi 5 on FreeBSD with Wifibox"
weight = 20
description = "How I measured local wireless throughput and verified unattended startup on a ThinkPad X1 Carbon."
+++

## Overcoming FreeBSD Wireless Performance Limitations Through Virtualization

*22 December 2026 · Revised 26 December 2026 · ThinkPad X1 Carbon, 6th generation · FreeBSD 15.2-RELEASE*

My laptop already had a Wi-Fi 5 radio. Why were file transfers usually running at just 2–3 MB/s? I wanted to see how much traffic the existing hardware could carry while keeping FreeBSD as my desktop. I also wanted to be able to unplug Ethernet, shut down, and start the laptop somewhere else without having to bring up Wi-Fi by hand.

I measured **207 Mbps down and 168 Mbps up** over the local wireless network. The laptop connected automatically after a cold boot, and I spent **$0 on additional hardware**.

## Measuring the access point first

An Internet speed test would have introduced a bottleneck of its own. My service was limited to 35 Mbps downstream and 5 Mbps upstream. I used a Raspberry Pi 5 as both the access point and a local iperf3 server so the test traffic stayed on the LAN.

I used a second ThinkPad, a T470s, to test the access point independently of the FreeBSD configuration. I widened the channel from 20 to 80 MHz, using Wi-Fi 5 on channel 36 for the wider setting.

| Metric (Mbps) | 20 MHz | 80 MHz | Ratio |
|---|---:|---:|---:|
| Negotiated TX | 86.7 | 433.3 | 5.00× |
| T470s download | 54.4 | 211 | 3.88× |

The negotiated transmit rate rose fivefold. The T470s received data at just under four times its earlier rate. That distinction shaped the rest of the investigation. I would judge the X1 Carbon by the data it could move, and I would need to account for the change at the access point.

## Giving Linux control of one device

On this installation, the native FreeBSD driver exposed only legacy 802.11a/g channels for the Intel Wireless-AC 8265. I used Wifibox to pass the radio through to a small Alpine Linux virtual machine running under bhyve. Alpine handled Wi-Fi association and network address translation. FreeBSD saw a virtual Ethernet interface.

![SSH from the trusted network passes through OPNsense and the Raspberry Pi access point to Alpine, which forwards it to FreeBSD over wifibox0.](/images/projects/wifibox/network.svg)

*Figure 1. Blue arrows trace outbound traffic to the local test server. Gold arrows trace an inbound SSH connection from the T480 to FreeBSD.*

I used one DHCP client on FreeBSD to manage both routes. Giving Ethernet the lower route metric let me keep the wired connection as the default. For the benchmark, I added a temporary route through the guest specifically for the Pi so that the cable could stay connected.

## What the X1 Carbon delivered

| Local test | Throughput | Equivalent decimal rate |
|---|---:|---:|
| Pi to X1 Carbon | 207 Mbps | 25.88 MB/s |
| X1 Carbon to Pi | 168 Mbps | 21.00 MB/s |

The X1 finished within 4 Mbps of the T470s download result on the wider channel. That was encouraging, although the runs lasted only about 15 seconds each and the upload sender reported 59 retransmissions. The difference between laptops is too small to interpret confidently from these runs alone.

The tempting calculation is to divide 25.88 by the historical 2–3 MB/s. But 25.88 is a unit conversion from a network benchmark, while the earlier figures came from everyday file transfers. The access point configuration also changed. I can report what the combined setup achieved. I cannot assign a speedup factor to Wifibox alone.

## Would it work before I logged in?

I powered down, disconnected Ethernet, and started the laptop. At two minutes of uptime, the log showed **zero users logged in**. Both ping targets returned all three replies, and the laptop resolved example.com. This established that wireless networking was available before a desktop session began. The check showed that Wi-Fi was ready within two minutes. I did not measure the exact connection time.

I also tested cable removal and reconnection. FreeBSD switched to the wireless route and DNS when I unplugged the cable. When I plugged it back in, Ethernet regained priority and wired SSH access returned.

One issue remains open. After a live guest restart, the host lost its virtual address and a DHCP rebind hung. A clean reboot restored service. Cold startup and recovery from a running guest failure deserve separate tests.

## Remote administration over Wi-Fi

Unplugging Ethernet left the X1 Carbon online, but how would I log in remotely? The wireless address belonged to the Alpine guest. FreeBSD’s SSH server listened on the other side of the guest’s network address translation (NAT).

I added an `iptables` rule in Alpine to forward connections from the trusted IPv4 subnet. For traffic arriving on a designated TCP port over Wi-Fi, the rule rewrites the destination address and port to those of the FreeBSD SSH server. OPNsense routes traffic between the trusted and private networks. This required no WAN port forward.

Restarting Wifibox reproduced the address loss described above. After a clean reboot, the forwarding rule was still in place. With Ethernet disconnected, I verified TCP connectivity from a ThinkPad T480 on the trusted network, then logged in to FreeBSD over SSH. FreeBSD handled authentication. I tested this path over IPv4 from the trusted network only.

## How I would isolate the effect

I would keep the Pi on channel 36 at 80 MHz, fix the laptop position, and alternate between native FreeBSD and Wifibox on the same X1 Carbon. For each configuration I would disconnect Ethernet, verify the route, and collect at least five 30-second runs in each direction. The following commands are for that follow-up protocol.

```sh
# On the Pi
iperf3 -s

# On the X1 Carbon, with PI set to the Pi's local address
route -n get "$PI"
iperf3 -c "$PI" -t 30 -i 1
iperf3 -c "$PI" -t 30 -i 1 -R
```

I would retain the one-second observations to inspect stalls and compare the median and spread of whole-run throughput across configurations. Each run would count as one observation.

[Download the benchmark summary](/data/wifibox/wifibox-results.csv) · Aggregate measurements and historical range bounds.

*I conducted the tests and evaluated the results with assistance from OpenAI’s ChatGPT for technical research, configuration guidance, troubleshooting, interpretation, and drafting.*
