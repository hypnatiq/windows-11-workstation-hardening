# Firewall and Connection Review

## Evidence captured for each decision

| Field | Why it mattered |
| --- | --- |
| Application and executable | Identified which program requested access. |
| Publisher and signer | Helped distinguish an expected binary from an unknown one. |
| Direction | Kept outbound requests separate from unsolicited inbound traffic. |
| Protocol and ports | Narrowed each rule to the communication actually observed. |
| Remote endpoint | Supported provider, service, and reputation research. |
| Network class | Separated loopback, multicast, private LAN, and public Internet traffic. |
| Rule priority | Showed which matching decision ESET would apply first. |
| Hit count | Showed that a rule matched, but not whether the decision was correct. |
| Functional test | Established whether the related Windows feature or application still worked. |

## Review sequence

### Establish the baseline

1. Install ESET before restoring the complete application set.
2. Disable the network adapter and restart the workstation.
3. Enable ESET's strict interactive prompt mode before reconnecting.
4. Re-enable the adapter and decide the Windows default prompts first.

### Add applications deliberately

5. Install applications in stages.
6. Launch or sign in to one application intentionally so its connection request has a known trigger.
7. Capture the ESET prompt before making a permanent decision.
8. Identify the application, signer, direction, protocol, endpoint, and port.
9. Classify the destination as loopback, multicast, private LAN, or public Internet.
10. For a public address, research provider registration and the documented service relationship.
11. Check the address in AbuseIPDB and record the date, score, report count, and provider context.
12. Create the narrowest practical application-specific rule.
13. Name the rule so its action, direction, application, and purpose are visible in the list.
14. Test the feature that caused the prompt. Account and Xbox connections, for example, were allowed when the related sign-in was intentionally performed.
15. Keep, revise, or revert the rule based on the repeated test.
16. Capture the final rule list and preserve the original evidence privately.

## Decision language

- **Allow:** required for the intended feature and constrained to the observed need.
- **Block:** unnecessary for the intended use or intentionally restricted.
- **Review:** ownership, purpose, or impact still needed a test before a lasting decision.
- **Restore:** a rule caused a verified regression and the prior working behavior was re-established.

## Representative investigations

### Windows Explorer and certificate services

Windows Explorer requested outbound TCP port 80 access while signed files and installers were being inspected. The destinations resolved to DigiCert and GlobalSign certificate-status infrastructure. This led to narrowly scoped certificate-validation rules instead of unrestricted Explorer access.

### Local discovery protocols

Several prompts used multicast addresses rather than individual devices. The review separated:

- mDNS on UDP 5353
- LLMNR on UDP 5355
- SSDP on UDP 1900
- IGMP multicast group management
- IPv4 and IPv6 loopback

This prevented local discovery traffic from being described as an unknown external server.

### Private device identification

An inbound request from a private address initially appeared unfamiliar. Network checks showed that it belonged to the second PC. The resulting policy reflected the intended relationship between the two computers without presenting the private address publicly.

### Start and Search recovery

Saved rule screenshots showed an outbound Windows host-process rule targeting IPv6 loopback. Disabling that block and restarting Search restored the failed Start and Search behavior. The original task was repeated after the correction, which provided the verification.

## Evidence handling

The public screenshots retain the firewall decisions, public destinations, ports, priorities, and hit counts needed to understand the work. Private addresses, device labels, user paths, and the taskbar are removed. The full ESET export and unsanitized screenshots remain private.

