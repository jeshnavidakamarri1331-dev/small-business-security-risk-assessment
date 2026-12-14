# Sam's Scoops: Small Business Cybersecurity Case Study

**Category:** Cybersecurity Fundamentals | Security Awareness | Risk Assessment | Small Business Security

**Focus areas:** Phishing, malware and ransomware, network security, account security, and practical security controls for a non-technical team.

![Three priority threats for Sam's Scoops](docs/images/threat-overview.svg)

## Executive Summary

Sam's Scoops is a small ice cream business building an online presence through email, social media, digital payments, and customer Wi-Fi. The team is skilled at serving customers, but has limited experience with online safety.

This case study identifies three priority threats for the business:

1. **Phishing and account takeover**
2. **Malware and ransomware**
3. **Unsecured Wi-Fi and router configuration**

For each threat, the report explains the vulnerability, the business risk, a realistic attack scenario, the possible impact, and practical mitigation steps. The goal is not to recommend expensive tools first. The goal is to build strong basic habits: verify messages, use multi factor authentication, keep systems updated, maintain tested backups, and separate customer Wi-Fi from business systems.

## Why I Did This Case Study

I completed this case study to practice translating cybersecurity concepts into clear guidance for a small business audience. Many security incidents do not begin with advanced hacking. They often begin with a convincing message, a reused password, an outdated device, or a poorly configured network.

This project demonstrates my ability to:

- Identify common threats to a small organization.
- Explain technical terms in simple language.
- Connect vulnerabilities to real business impact.
- Recommend practical, low-cost security controls.
- Present findings in a format that non-technical staff can follow.
- Organize security learning as a public GitHub portfolio project.

## Scope and Assumptions

This is an educational case study, not a penetration test or a formal audit of a real business.

Assumptions used in this report:

- Sam's Scoops uses email and social media for customers, suppliers, and promotions.
- The shop accepts card or digital payments through a point of sale system, called a POS.
- Staff use at least one computer or tablet for business tasks.
- Customers may expect free Wi-Fi in the shop.
- The team has limited cybersecurity training and needs simple, repeatable procedures.

Out of scope:

- Testing real systems or accounts.
- Reviewing payment card industry requirements in detail.
- Recommending a specific commercial security product.
- Handling a live incident.

## Key Assets to Protect

An **asset** is anything valuable that the business needs to protect.

| Asset | Why it matters | Example risk |
|---|---|---|
| Email account | Supplier messages, password resets, invoices | Account takeover and fake payment requests |
| Social media accounts | Brand, promotions, customer trust | Fake posts, scams sent to followers |
| POS system | Sales and payment processing | Downtime, lost revenue, payment disruption |
| Customer and staff data | Privacy and trust | Data exposure and reputational harm |
| Business files | Recipes, schedules, invoices, records | Ransomware encryption or deletion |
| Router and Wi-Fi network | Connects staff, POS, and customers | Unauthorized access to business devices |
| Banking and payment accounts | Money movement and refunds | Fraud and financial loss |

## Security Terminology

| Term | Simple meaning |
|---|---|
| **Vulnerability** | A weakness that an attacker can use, such as a weak password or outdated software. |
| **Threat** | Something that can cause harm, such as a phishing email or ransomware. |
| **Risk** | The chance of harm and how serious the impact could be. |
| **Attack** | The action an attacker takes to exploit a vulnerability. |
| **Mitigation / control** | A step that reduces risk, such as MFA, updates, backups, or network segmentation. |
| **Phishing** | A fake message that pretends to be from a trusted sender to steal information or money. |
| **Malware** | Harmful software designed to damage, spy, steal, or disrupt. |
| **Ransomware** | Malware that locks files or systems and demands payment. |
| **Account takeover** | When an attacker gains control of someone else's account. |
| **MFA** | Multi factor authentication. A second proof after the password, such as an app code. |
| **POS** | Point of sale system used to take orders and payments. |
| **Router** | The device that connects the shop network to the internet. |
| **Network segmentation** | Separating devices into different networks so one group cannot easily reach another. |
| **Endpoint protection** | Security software on computers and devices that helps detect and block malware. |
| **Backup** | A separate copy of important files used for recovery after loss or ransomware. |
| **Incident response** | The steps taken to contain, investigate, and recover from a security problem. |
| **CIA triad** | Confidentiality, integrity, and availability. Protecting secrecy, correctness, and access to systems and data. |

## Risk Summary

| Priority | Threat | Likelihood | Impact | Main business effect |
|---|---|---|---|---|
| High | Phishing and account takeover | High | High | Stolen accounts, fraud, loss of customer trust |
| High | Malware and ransomware | Medium | High | POS downtime, locked files, recovery cost |
| Medium | Unsecured Wi-Fi and router | Medium | Medium to High | Unauthorized network access, payment disruption |

## How a Simple Attack Can Grow

```mermaid
flowchart LR
    A[Fake message or weak setting] --> B[Staff click, password entry, or network access]
    B --> C[Account, device, or network compromise]
    C --> D[Data theft, fraud, ransomware, or downtime]
    D --> E[Lost sales and loss of trust]
```

The lesson is simple: stopping the first step is usually easier and cheaper than recovering after compromise.

---

## Threat 1: Phishing and Account Takeover

### Vulnerability

Staff may use email and social media to contact suppliers and customers, manage promotions, and receive payment or delivery updates. Without training, they may not notice a fake message, a lookalike sender address, or a fake login page.

### Risk

A staff member could click a harmful link, open a dangerous attachment, approve a fake login request, or enter the shop password on a page controlled by an attacker.

### Attack Scenario

A criminal sends an email that looks like a supplier invoice or a warning that the shop's social media account will be closed. The link leads to a fake login page. If a staff member enters the password, the attacker can take over the account, read private messages, send fake payment requests, change recovery settings, or lock the team out.

This relates to the MITRE ATT&CK technique **Phishing (T1566)** and the use of stolen credentials through **Valid Accounts (T1078)**.

### Business Impact

- **Confidentiality:** Private messages, invoices, or customer details may be exposed.
- **Integrity:** Attackers may send false messages or change account information.
- **Availability:** The team may lose access to email or social media during a busy period.
- **Financial impact:** Fake invoices or payment changes can cause direct money loss.
- **Reputation impact:** Customers may receive scam messages from a trusted shop account.

### Mitigation

- Check the sender's full email address, not only the display name.
- Be careful with urgent requests for money, passwords, gift cards, or bank detail changes.
- Do not use links in unexpected messages to log in. Open the real website by typing the address yourself or using a saved bookmark.
- Verify payment changes through a known phone number, not contact details in the suspicious message.
- Use a different long password for each important account. A password manager can help.
- Turn on MFA for email, banking, social media, cloud storage, and POS accounts.
- Limit account access. Only staff who need admin access should have it.
- Report suspicious messages quickly instead of deleting them silently.

**Do:** Stop, check the sender, and verify unusual requests through a trusted channel.

**Do not:** Share passwords, MFA codes, or bank details by email or social media.

---

## Threat 2: Malware and Ransomware

### Vulnerability

The shop computer or POS may run old software. Staff may download free tools from unknown websites, open unexpected attachments, or use unknown USB drives. Backups may be missing, untested, or stored on the same device that ransomware can encrypt.

### Risk

One infected device could affect other devices on the same network. It could also stop the shop from taking orders or payments.

### Attack Scenario

A criminal hides malware in an email attachment that looks like an invoice, delivery note, or job application. After it is opened, ransomware encrypts business files and may disrupt POS data. The shop loses access to records, faces cancelled sales, and spends time and money recovering systems.

This relates to the MITRE ATT&CK technique **Data Encrypted for Impact (T1486)**.

### Business Impact

- **Availability:** POS, files, and daily operations may stop.
- **Confidentiality:** Customer, staff, or financial data may be stolen before encryption.
- **Integrity:** Files may be changed, deleted, or made unusable.
- **Financial impact:** Recovery work, replacement devices, refunds, and lost sales can be expensive.
- **Reputation impact:** Customers may lose confidence if the shop cannot explain what happened.

### Mitigation

- Keep the operating system, browser, POS software, router firmware, and other apps updated.
- Enable automatic updates where possible.
- Use trusted antivirus or endpoint protection and keep it updated.
- Download software only from the official website or app store.
- Do not open unexpected attachments, even if they look like invoices.
- Do not plug unknown USB drives into shop devices.
- Use standard user accounts for daily work. Reserve admin access for trusted setup tasks.
- Back up important files regularly using the 3-2-1 idea: three copies, two different storage types, and one copy kept separate or offline.
- Test backups to confirm that files can actually be restored.
- Keep a short recovery list: POS provider, bank, internet provider, email admin, and backup location.

**Do:** Update devices, use official software, and keep tested backups.

**Do not:** Turn off security warnings or install tools from unknown websites.

---

## Threat 3: Unsecured Wi-Fi and Router Configuration

### Vulnerability

The shop may still use the router's default admin password. Customers, staff devices, and the POS may share the same Wi-Fi network. Remote router management may be enabled even when the team does not need it.

### Risk

A nearby attacker or an infected customer device may have an easier path to staff devices or the POS if everything is on one network.

### Attack Scenario

An attacker tries a default or weak router password, joins the network, looks for connected devices, or interrupts internet access during busy hours. This could expose business information, disrupt card payments, or stop online orders.

### Business Impact

- **Confidentiality:** Business devices may be easier to discover or access.
- **Integrity:** Router settings could be changed without permission.
- **Availability:** Internet, POS, and online ordering may stop working.
- **Customer impact:** Poor separation can make customers and staff share the same risk.

### Mitigation

- Change the router admin password from the default.
- Use WPA3 when available. If WPA3 is not available, use WPA2 with a long and unique Wi-Fi password.
- Create a separate guest Wi-Fi network for customers.
- Keep the POS and staff devices on a private business network.
- Turn off remote router management if the team does not need it.
- Update router firmware when updates are available.
- Review connected devices regularly and remove devices the team does not recognize.
- Place the router in a staff-only area where customers cannot reset or unplug it.

![Recommended network segmentation for Sam's Scoops](images/network-segmentation.svg)

**Do:** Separate customer Wi-Fi from business systems.

**Do not:** Put the POS, staff laptop, and customer phones on one open network.

---

## Recommended Security Controls Roadmap

### Immediate: First 24 to 48 Hours

- Turn on MFA for email, social media, banking, cloud, and POS accounts.
- Change shared, weak, reused, and default passwords.
- Confirm who has admin access to each important account.
- Check that customer Wi-Fi is separate from the POS and staff network.
- Make one clean backup of critical business files.

### Short Term: First Two Weeks

- Update all shop devices, POS software, browsers, and router firmware.
- Create a one-page staff checklist for suspicious messages and payment changes.
- Set up a password manager for business accounts.
- Test restoring a file from backup.
- Write down emergency contacts for the bank, POS provider, internet provider, and email admin.

### Ongoing: Monthly Habits

- Review account access when staff join or leave.
- Check for software and router updates.
- Review connected Wi-Fi devices.
- Practice one short security example with the team, such as spotting a phishing message.
- Confirm backups completed successfully.

## Staff Do's and Don'ts Checklist

### Do

- Use long, unique passwords.
- Turn on MFA for important accounts.
- Check unexpected links, attachments, and payment requests.
- Verify bank detail changes through a known phone number.
- Keep devices, apps, POS software, and router firmware updated.
- Back up important files and test the backups.
- Use separate Wi-Fi networks for customers and business devices.
- Report a suspicious message or device problem quickly.

### Don't

- Share passwords or MFA codes.
- Reuse the same password for important accounts.
- Open unexpected attachments.
- Download software from unknown websites.
- Use unknown USB drives on shop devices.
- Keep the router's default password.
- Ignore software update or security warnings.
- Pay urgent invoices without checking with the owner or manager.

## Mini Incident Response Playbook

If something looks wrong:

1. **Contain:** Stop using the affected account or device for payments and private work. Disconnect the device from Wi-Fi if malware is suspected.
2. **Report:** Tell the owner or manager what happened, when it started, and what was clicked or changed.
3. **Protect accounts:** Change important passwords from a clean device and review MFA and recovery settings.
4. **Contact providers:** Call the bank or payment provider if money or payment information may be involved. Contact the POS or email provider for account recovery help.
5. **Recover:** Restore files from a clean backup after the device is checked.
6. **Learn:** Write down what happened and update the staff checklist so the same mistake is less likely to happen again.

## Conclusion

Sam's Scoops does not need complex tools to improve online safety. The most useful first steps are simple, repeatable habits: slow down before clicking, use MFA, keep devices updated and backed up, and separate customer Wi-Fi from business systems.

These controls reduce the chance of account takeover, ransomware, and unwanted access to the shop network. They also help the team recover faster and communicate clearly if a problem happens.

## Repository Guide

- `README.md` - Main case study report.
- `images/` - Diagrams used in the report.
- `docs/staff-checklist.md` - One-page daily checklist for shop staff.
- `docs/incident-response-playbook.md` - Simple steps to follow if something goes wrong.
- `docs/glossary.md` - Security terms explained in simple language.
- `references.md` - Sources and frameworks used for guidance.

## Skills Demonstrated

- Security awareness and user education
- Threat identification and risk explanation
- Phishing, malware, ransomware, and network security fundamentals
- Account security and MFA guidance
- Backup and recovery planning
- Network segmentation for a small business
- Technical writing for a non-technical audience
- GitHub documentation and portfolio presentation

## References

- Cybersecurity and Infrastructure Security Agency, CISA: phishing, ransomware, MFA, and small business guidance.
- National Institute of Standards and Technology, NIST Cybersecurity Framework 2.0: Govern, Identify, Protect, Detect, Respond, and Recover.
- MITRE ATT&CK: Phishing (T1566), Valid Accounts (T1078), and Data Encrypted for Impact (T1486).
- UK National Cyber Security Centre, NCSC: small business cyber security guidance.

## Author

**Jeshnavi Sri Kavitha Dakamarri**  
M.S. in Cybersecurity, University of North Texas  
Interested in SOC analysis, security operations, GRC, and practical security awareness.
