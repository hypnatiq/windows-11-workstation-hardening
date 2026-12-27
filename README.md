# Windows 11 Workstation Rebuild and Firewall Hardening

I rebuilt my primary Windows 11 Pro workstation so I could restore it deliberately, review each application's network access, and document how individual firewall decisions affected normal Windows use.

The finished ESET policy contained 99 enabled custom rules in priority order: 73 allow decisions and 26 block decisions. The strongest troubleshooting result came when Start and Search stopped working. My screenshots preserved the rules I had changed, which let me trace the failure to blocked outbound IPv6 loopback traffic, restore access to `::1`, restart Search, and repeat the original test successfully.

## What I did

- Preserved project and recovery data before the clean installation.
- Reinstalled Windows 11 Pro and restored applications in controlled stages.
- Replaced Bitdefender with ESET and used Interactive Mode to review connection prompts.
- Disabled the network adapter, restarted the workstation, enabled ESET's strict prompt mode, and then restored network access so the Windows baseline prompts appeared before third-party applications were added.
- Created application-specific rules instead of broadly allowing unfamiliar traffic.
- Installed applications in stages and allowed sign-in or feature-specific connections only when I intentionally used the related function, including Microsoft account and Xbox app sign-in.
- Recorded application identity, signer, direction, protocol, endpoint, port, network class, rule priority, and hit count.
- Researched unfamiliar public destinations, their registered provider context, their connection to Microsoft or another service, and their AbuseIPDB reputation.
- Captured both the individual connection prompts and the final firewall rule set.
- Repeated affected tasks after each meaningful change so a working result, not the rule alone, determined the outcome.

## How the review developed

I started by checking unfamiliar connections manually. A Windows Explorer request led me to DigiCert certificate-status services. Local multicast requests led me to separate mDNS, LLMNR, SSDP, loopback, LAN, and Internet traffic instead of treating every alert as an external connection. A private address I did not immediately recognize was identified as my second PC before I made a lasting decision.

As the number of prompts grew, I used AI assistance to make the repeated research faster. I still made the firewall changes, captured the evidence, tested the applications, and verified the results. The assisted review followed the same questions I had already begun using manually:

1. Which application or Windows service opened the connection?
2. Is the executable signed and running from the expected location?
3. Is the destination loopback, multicast, private LAN, or public Internet?
4. Which protocol and remote port are involved?
5. Who operates the public address, and is the service relationship supported by documentation?
6. What does AbuseIPDB report about the address at the time of review?
7. What breaks or continues working after the rule changes?

## Controlled build sequence

1. Install Windows 11 Pro and preserve the clean rebuild state.
2. Install ESET before restoring the full application set.
3. Disable the network adapter and restart the workstation.
4. Enable ESET's strict interactive prompt mode while the adapter is still disabled.
5. Re-enable the adapter and review the Windows default connection prompts first.
6. Allow or block each Windows request according to its application, service, endpoint, protocol, and intended use.
7. Install third-party applications in controlled stages.
8. Launch and sign in to each application deliberately, then review the prompts produced by that action.
9. Create feature-specific rules when a function was intentionally used, such as permitting the Microsoft account connection required for Xbox sign-in.
10. Retest Windows and each application after its rules were applied.

This order helped distinguish Windows baseline traffic from requests introduced by later software and tied new prompts to the action that produced them.

The process, source checks, and connection inventory are documented in [Firewall and connection review](docs/firewall-and-connection-review.md). The public-address reputation checks are recorded in [IP reputation review](docs/ip-reputation-review.md).

## Final custom firewall policy

| Decision | Enabled custom rules |
| --- | ---: |
| Allow | 73 |
| Block | 26 |
| Total | 99 |

ESET also contained 62 built-in rules. I kept them outside this count so the result describes the policy I created and reviewed.

The custom rules covered Windows services, DNS, DHCP, certificate validation, browsers, security services, gaming components, local discovery, loopback, communication between my computers, and application-specific public destinations. I used rule priority and hit counts to see what matched, then checked the related feature instead of treating a match as proof that the rule was correct.

### Final firewall screenshots

The screenshots below show the finished custom-rule list in ESET. Two private LAN addresses are masked and the Windows taskbar is cropped; the continuation overlap is retained so the rule sequence remains visible. Public destinations and all other firewall evidence remain unchanged.

<p align="center"><kbd><img src="evidence/eset-final-rules-01.png" alt="ESET custom firewall rules, priorities 63 through 106" width="100%"></kbd></p>

<p align="center"><kbd><img src="evidence/eset-final-rules-02.png" alt="ESET custom firewall rules, priorities 101 through 145" width="100%"></kbd></p>

<p align="center"><kbd><img src="evidence/eset-final-rules-03.png" alt="ESET custom firewall rules, priorities 118 through 161" width="100%"></kbd></p>

## Start and Search troubleshooting

Start opened, but the icons and Search results stopped working while I was refining the deny rules. Because the failure appeared during the firewall changes, I reviewed the firewall before resetting Windows components.

### What I noticed

- Start and Search had worked before the recent rule changes.
- The saved screenshots showed the exact rule names, destinations, directions, and hit counts.
- The rule blocking outbound traffic to `::1` applied to a Windows host process and included child processes.
- `::1` is the IPv6 loopback address, so the rule was blocking communication inside the workstation rather than traffic to the LAN or Internet.

### How I knew what to restore

The screenshots gave me a before-state and a list of recent firewall decisions. I compared the rules that could affect Windows services, disabled the outbound IPv6 loopback block, restarted the Search process, and repeated the same Start and Search action that had failed.

Start and Search worked again without resetting the firewall or removing the other hardening rules. That test isolated the loopback decision as the change associated with the failure and showed why loopback needs its own network classification and recovery warning.

## Connection examples

- **Certificate validation:** Windows Explorer contacted DigiCert and GlobalSign status services over TCP port 80 while Windows inspected signed files. I restricted the decision to the relevant application, destination, protocol, and port.
- **Local discovery:** ChatGPT, NVIDIA, and Windows components generated mDNS, LLMNR, SSDP, and multicast traffic. I treated those addresses as local discovery groups, not unknown Internet hosts.
- **Device identification:** A private address first appeared unfamiliar. I checked the network and confirmed it belonged to my second PC before applying the intended inbound policy.
- **Dynamic application traffic:** Discord voice used changing public addresses and ports. I tested application-specific rules and documented why a single-IP allowlist did not fit that behavior.
- **Public destination review:** Microsoft, Google, Cloudflare, and game-related addresses visible in the final rules were checked for provider context and AbuseIPDB reputation. Reputation was one signal, not a substitute for application identity, service documentation, or functional testing.

### Representative AbuseIPDB checks

These four result screens connect the firewall evidence to the time-stamped reputation review. The full twelve-address table remains in [IP reputation review](docs/ip-reputation-review.md).

<p align="center"><kbd><img src="evidence/abuseipdb-20.184.175.11.jpg" alt="Microsoft destination showing a 16 percent caution score" width="100%"></kbd></p>

<p align="center"><kbd><img src="evidence/abuseipdb-184.25.127.149.jpg" alt="Akamai destination showing no reports and a zero percent score" width="100%"></kbd></p>

<p align="center"><kbd><img src="evidence/abuseipdb-172.67.217.233.jpg" alt="Cloudflare destination showing a zero percent score and four historical reports" width="100%"></kbd></p>

<p align="center"><kbd><img src="evidence/abuseipdb-185.30.165.134.jpg" alt="GunZ destination showing a zero percent score and FNX provider context" width="100%"></kbd></p>

## How this informs HypNO

This project gave HypNO a real firewall policy and a verified recovery incident to study.

- Show the application, signer, direction, protocol, network class, endpoint, port, and evidence together.
- Distinguish loopback, multicast, LAN, and Internet traffic before recommending a decision.
- Warn before blocking DNS, DHCP, Windows time, or loopback communication.
- Keep the original rule and a reversible recovery path with every change.
- Treat reputation data as context, not a verdict.
- Recheck application behavior after enforcement.

The project now stands on its own as a Windows rebuild, endpoint hardening, connection research, and firewall troubleshooting record. Its findings feed HypNO's Windows and Microsoft Defender integration without turning this work into a HypNO subproject.

