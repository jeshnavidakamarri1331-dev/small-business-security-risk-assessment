![Sam's Scoops: Small Business Cybersecurity Case Study](images/banner.svg)

**Category:** Cybersecurity Fundamentals | Security Awareness | Risk Assessment | Small Business Security

A practical case study on protecting a small ice cream business from phishing, malware and ransomware, and unsecured Wi-Fi.

![Three priority threats for Sam's Scoops](docs/images/threat-overview.svg)

### 1. Overview

Sam's Scoops is a small ice cream business building an online presence through email, social media, digital payments, and customer Wi-Fi. The team is skilled at serving customers, but has limited experience with online safety.

This report identifies three priority threats and explains, in simple language:

- The **vulnerability**, meaning the weakness an attacker can use.
- The **risk**, meaning the chance and seriousness of harm.
- A realistic **attack scenario**.
- The **business impact**.
- Practical **mitigation** steps the team can follow.

The main message is simple: Sam's Scoops does not need expensive tools first. It needs strong basic habits. Verify messages, use multi factor authentication, keep systems updated, maintain tested backups, and separate customer Wi-Fi from business systems.

### 2. Why I Did This Case Study

I completed this case study to practice translating cybersecurity concepts into clear guidance for a small business audience.

Many incidents do not begin with advanced hacking. They often begin with a convincing message, a reused password, an outdated device, or a poorly configured network. This project shows how those small weaknesses can affect sales, customer trust, and daily operations.

Skills practiced in this project include threat identification, risk explanation, security awareness writing, basic control selection, backup planning, network segmentation, and GitHub documentation.

### 3. Scope and Assumptions

This is an educational case study, not a penetration test or formal audit of a real business.

Assumptions:

- Sam's Scoops uses email and social media for customers, suppliers, and promotions.
- The shop accepts card or digital payments through a point of sale system, called a POS.
- Staff use at least one computer or tablet for business tasks.
- Customers may expect free Wi-Fi in the shop.
- The team has limited cybersecurity training and needs simple, repeatable procedures.

Out of scope: testing real systems, detailed payment card compliance review, product selection, and live incident handling.

### 4. Assets to Protect

An **asset** is anything valuable that the business needs to protect.

| Asset | Why it matters | Example risk |
|---|---|---|
| Email account | Supplier messages, invoices, password resets | Account takeover and fake payment requests |
| Social media accounts | Brand, promotions, customer trust | Fake posts and scams sent to followers |
| POS system | Orders and payment processing | Downtime and lost revenue |
| Customer and staff data | Privacy and trust | Data exposure and reputational harm |
| Business files | Recipes, schedules, invoices, records | Ransomware encryption or deletion |
| Router and Wi-Fi | Connects staff, POS, and customers | Unauthorized access to business devices |
| Banking and payment accounts | Money movement and refunds | Fraud and financial loss |

### 5. Threat Summary

| Priority | Threat | Likelihood | Impact | Main business effect |
|---|---|---|---|---|
| High | Phishing and account takeover | High | High | Stolen accounts, fraud, loss of trust |
| High | Malware and ransomware | Medium | High | POS downtime, locked files, recovery cost |
| Medium | Unsecured Wi-Fi and router | Medium | Medium to High | Unauthorized network access, payment disruption |

```mermaid
flowchart LR
    A[Fake message or weak setting] --> B[Click, password entry, or network access]
    B --> C[Account, device, or network compromise]
    C --> D[Data theft, fraud, ransomware, or downtime]
    D --> E[Lost sales and loss of trust]
```

Stopping the first step is usually easier and cheaper than recovering after compromise.

### 6. Threat 1: Phishing and Account Takeover

**Phishing** is a fake message that pretends to come from a trusted person or company. The goal is usually to steal a password, payment details, or other private information.

#### Vulnerability

Staff use email and social media for suppliers, customers, promotions, and payment updates. Without training, they may not notice a fake sender address, urgent language, or a fake login page.

#### Risk and Attack Scenario

A criminal sends an email that looks like a supplier invoice or a warning that the shop's social media account will be closed. The link leads to a fake login page. If a staff member enters the password, the attacker can take over the account, read private messages, send fake payment requests, change recovery settings, or lock the team out.

This relates to MITRE ATT&CK **Phishing (T1566)** and **Valid Accounts (T1078)**.

#### Business Impact

Private information may be exposed, false messages may be sent from a trusted account, money may be lost through fake invoices, and customers may lose confidence in the shop.

#### Mitigation

- Check the sender's full email address, not only the display name.
- Be careful with urgent requests for money, passwords, gift cards, or bank detail changes.
- Do not log in through links in unexpected messages. Type the real website address yourself or use a saved bookmark.
- Verify payment changes through a known phone number.
- Use long, unique passwords. A password manager can help.
- Turn on **multi factor authentication (MFA)** for email, banking, social media, cloud storage, and POS accounts. MFA asks for a second proof after the password, such as an app code.
- Limit admin access to staff who truly need it.
- Report suspicious messages quickly.

**Do:** Stop, check, and verify unusual requests through a trusted channel.  
**Do not:** Share passwords, MFA codes, or bank details by email or social media.

### 7. Threat 2: Malware and Ransomware

**Malware** is harmful software. **Ransomware** is malware that locks files or systems and demands payment.

#### Vulnerability

The shop computer or POS may run old software. Staff may download free tools from unknown websites, open unexpected attachments, or use unknown USB drives. Backups may be missing, untested, or stored where ransomware can also encrypt them.

#### Risk and Attack Scenario

A criminal hides malware in an attachment that looks like an invoice, delivery note, or job application. After it is opened, ransomware encrypts business files and may disrupt POS data. The shop loses access to records, faces cancelled sales, and spends time and money recovering.

This relates to MITRE ATT&CK **Data Encrypted for Impact (T1486)**.

#### Business Impact

Daily operations may stop, files may become unusable, private data may be stolen, and recovery may require outside help, replacement devices, refunds, and lost sales.

#### Mitigation

- Keep the operating system, browser, POS software, router firmware, and apps updated.
- Enable automatic updates where possible.
- Use trusted antivirus or **endpoint protection**, which helps detect and block malware on devices.
- Download software only from official websites or app stores.
- Do not open unexpected attachments or use unknown USB drives on shop devices.
- Use standard user accounts for daily work. Reserve admin access for trusted setup tasks.
- Back up important files regularly. Keep at least one copy separate or offline.
- Test backups to confirm files can actually be restored.
- Keep emergency contacts ready: POS provider, bank, internet provider, email admin, and backup location.

**Do:** Update devices, use official software, and keep tested backups.  
**Do not:** Turn off security warnings or install tools from unknown websites.

### 8. Threat 3: Unsecured Wi-Fi and Router Configuration

A **router** connects shop devices to the internet. **Network segmentation** means separating devices into different networks so one group cannot easily reach another.

#### Vulnerability

The shop may still use the router's default admin password. Customers, staff devices, and the POS may share the same Wi-Fi network. Remote router management may be enabled even when the team does not need it.

#### Risk and Attack Scenario

An attacker tries a default or weak router password, joins the network, looks for connected devices, changes router settings, or interrupts internet access during busy hours. This could expose business devices or stop card payments and online orders.

#### Business Impact

Business systems may be easier to discover, router settings may be changed without permission, and internet or payment services may become unavailable.

#### Mitigation

- Change the router admin password from the default.
- Use WPA3 when available. If not, use WPA2 with a long and unique Wi-Fi password.
- Create a separate guest Wi-Fi network for customers.
- Keep the POS and staff devices on a private business network.
- Turn off remote router management if it is not needed.
- Update router firmware when updates are available.
- Review connected devices regularly and remove devices the team does not recognize.
- Place the router in a staff-only area.

![Recommended network segmentation for Sam's Scoops](docs/images/network-segmentation.svg)

**Do:** Separate customer Wi-Fi from business systems.  
**Do not:** Put the POS, staff laptop, and customer phones on one open network.

### 9. Recommended Action Plan

#### First 24 to 48 Hours

- Turn on MFA for email, social media, banking, cloud, and POS accounts.
- Change shared, weak, reused, and default passwords.
- Confirm who has admin access to each important account.
- Separate customer Wi-Fi from the POS and staff network.
- Make one clean backup of critical business files.

#### First Two Weeks

- Update shop devices, POS software, browsers, and router firmware.
- Set up a password manager for business accounts.
- Test restoring a file from backup.
- Write down emergency contacts.
- Brief staff using the one-page checklist in `docs/staff-checklist.md`.

#### Monthly Habits

- Review account access when staff join or leave.
- Check for software and router updates.
- Review connected Wi-Fi devices.
- Confirm backups completed successfully.
- Practice one short phishing example with the team.

### 10. Staff Checklist and Incident Steps

Daily rule: **slow down before clicking, verify unusual requests, and report problems quickly.**

Full staff guidance is kept in separate files so this README stays focused:

- [Staff checklist](docs/staff-checklist.md)
- [Mini incident response playbook](docs/incident-response-playbook.md)
- [Security glossary](docs/glossary.md)

If something looks wrong: contain the problem, report it to the owner or manager, change passwords from a clean device, contact the bank or provider if money may be involved, recover from a clean backup, and update the checklist with the lesson learned.

### 11. Key Terms

| Term | Simple meaning |
|---|---|
| Vulnerability | A weakness an attacker can use. |
| Threat | Something that can cause harm. |
| Risk | The chance of harm and how serious it could be. |
| Mitigation / control | A step that reduces risk. |
| MFA | A second proof after the password, such as an app code. |
| POS | Point of sale system for orders and payments. |
| Network segmentation | Separating devices into different networks. |
| Incident response | Steps to contain, investigate, and recover from a security problem. |

See the full [glossary](docs/glossary.md) for more terms.

### 12. Conclusion

Sam's Scoops does not need complex tools to improve online safety. The strongest first steps are simple and repeatable: verify messages, use MFA, keep devices updated, maintain tested backups, and separate customer Wi-Fi from business systems.

These habits reduce the chance of account takeover, ransomware, and unwanted network access. They also help the team recover faster and communicate clearly if a problem happens.

### 13. References

Guidance in this report is based on CISA small business resources, the NIST Cybersecurity Framework 2.0, MITRE ATT&CK, and UK NCSC small business guidance. See [references.md](references.md).

### Author

**Jeshnavi Sri Kavitha Dakamarri**  
M.S. in Cybersecurity, University of North Texas  
Interested in SOC analysis, security operations, GRC, and practical security awareness.
