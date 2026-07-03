# Firewall Configuration Report

## Firewall Software

Windows Defender Firewall with Advanced Security

---

## Firewall Rule Created

| Property | Value |
|----------|-------|
| Rule Name | Block Telnet Port 23 |
| Direction | Inbound |
| Protocol | TCP |
| Port | 23 |
| Action | Block Connection |
| Profiles | Domain, Private, Public |

---

## Test Performed

A firewall rule was created to block inbound TCP traffic on Port 23 (Telnet). The rule was verified in the Inbound Rules list and then removed to restore the default firewall configuration.

---

## Security Benefits

- Prevents insecure Telnet access
- Reduces attack surface
- Blocks unauthorized inbound traffic
- Improves endpoint security

---

## Conclusion

Windows Defender Firewall successfully blocked inbound traffic on TCP Port 23 using a custom firewall rule. The test demonstrated basic firewall administration and network traffic filtering.