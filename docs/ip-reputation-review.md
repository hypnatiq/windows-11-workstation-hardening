# IP Reputation Review

I checked every public IP address visible in the final ESET rule screenshots with AbuseIPDB on December 26, 2026. AbuseIPDB describes its confidence score as a report-based estimate of how likely an address is to have been involved in abusive activity. I used it as one current reputation signal alongside the application, signer, service relationship, provider, protocol, port, and functional test.

## Results

| ESET rule context | Public destination | Observed remote port | Provider context | AbuseIPDB result | Reports and recency |
| --- | --- | ---: | --- | --- | --- |
| Start Experiences | [`184.25.127.149`](https://www.abuseipdb.com/check/184.25.127.149) | 443 | Akamai, AS20940 | 0%, Low Risk | No reports on file |
| Start Experiences | [`20.184.175.11`](https://www.abuseipdb.com/check/20.184.175.11) | Any | Microsoft, AS8075 | 16%, Caution | 84 reports from 8 reporters, latest 4 days earlier |
| Windows Error Reporting | [`172.178.240.162`](https://www.abuseipdb.com/check/172.178.240.162) | 443 | Microsoft, AS8075 | 0%, Low Risk | 59 reports from 3 reporters, latest 3 months earlier |
| Windows Settings | [`4.152.89.97`](https://www.abuseipdb.com/check/4.152.89.97) | 443 | Microsoft, AS8075 | 12%, Caution | 11 reports from 4 reporters, latest 2 days earlier |
| WerFault | [`135.233.45.221`](https://www.abuseipdb.com/check/135.233.45.221) | 443 | Microsoft, AS8075 | 1%, Caution | 70 reports from 6 reporters, latest 3 weeks earlier |
| Windows Error Reporting | [`172.178.240.163`](https://www.abuseipdb.com/check/172.178.240.163) | 443 | Microsoft, AS8075 | 8%, Caution | 62 reports from 5 reporters, latest 3 weeks earlier |
| FGunZ Launcher | [`172.67.217.233`](https://www.abuseipdb.com/check/172.67.217.233) | 443 | Cloudflare, AS13335 | 0%, Low Risk | 4 reports from 3 reporters, latest 9 months earlier |
| FGunZ Launcher | [`142.251.211.67`](https://www.abuseipdb.com/check/142.251.211.67) | 80 | Google, AS15169 | 0%, Low Risk | 13 reports from 2 reporters, latest 5 months earlier |
| FGunZ Launcher | [`142.250.217.138`](https://www.abuseipdb.com/check/142.250.217.138) | 443 | Google, AS15169 | 0%, Low Risk | 4 reports from 3 reporters, latest 6 months earlier |
| FGunZ Launcher Fonts | [`142.250.188.2`](https://www.abuseipdb.com/check/142.250.188.2) | 443 | Google, AS15169 | 0%, Low Risk | 13 reports from 2 reporters, latest 3 months earlier |
| FGunZ Launcher Site | [`104.21.62.20`](https://www.abuseipdb.com/check/104.21.62.20) | 443 | Cloudflare, AS13335 | 0%, Low Risk | 3 reports from 2 reporters, latest 2 years earlier |
| GunZ | [`185.30.165.134`](https://www.abuseipdb.com/check/185.30.165.134) | Any | FNX Tecnologia, AS60503 | 0%, Low Risk | 2 reports from 2 reporters, latest 4 months earlier |

The scores above are a time-stamped reputation snapshot, not a permanent safety label. A low score does not prove that a destination is safe, and a caution score does not prove that the observed application connection was malicious. Shared cloud and CDN addresses can host many unrelated services, and report totals can outlive the activity that produced them.

For that reason, I did not use AbuseIPDB by itself to allow or block an address. I kept the score beside the application, destination, provider, port, rule priority, hit count, and functional test.

## Addresses handled differently

Private, loopback, broadcast, and multicast addresses were not submitted as public-IP reputation checks. They were classified by network function instead:

- `127.0.0.1` and `::1` are local loopback addresses.
- RFC 1918 addresses identify private LAN devices.
- `224.0.0.251` and `ff02::fb` are mDNS multicast groups.
- `224.0.0.252` and `ff02::1:3` are LLMNR multicast groups.
- `239.255.255.250` is used for SSDP discovery.

Those classifications were more useful than an Internet reputation lookup because the traffic never represented an ordinary public website destination.

