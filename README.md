# Microsoft 365 SPF, DKIM, DMARC & Entra ID Security Checklist

Standardized DNS authentication templates (SPF, Autodiscover, DKIM, DMARC) and Microsoft Entra ID Multi-Factor Authentication (MFA) hardening checklist for UAE SMEs.

Maintained by **[FixBee IT Services](https://www.fixbeeit.com/)** (Dubai, UAE).

## Full Guides & Microsoft 365 Support
- **[Microsoft 365 Setup, DNS & Security Guide](https://www.fixbeeit.com/blog-m365-setup.html)**
- **[Microsoft 365 Support & Administration (Dubai, UAE)](https://www.fixbeeit.com/microsoft-365-support.html)**
- **[Fix Outlook OST & Microsoft 365 Sync Issues](https://www.fixbeeit.com/blog-outlook-ost-m365-fix.html)**

## 1. Email Authentication & DNS Templates
See `dns-records-template.txt` for copy-ready records:
- **SPF:** `v=spf1 include:spf.protection.outlook.com -all`
- **Autodiscover:** CNAME `autodiscover` -> `autodiscover.outlook.com`
- **DKIM:** Two CNAME selectors (`selector1._domainkey`, `selector2._domainkey`) enabled in Microsoft 365 Defender
- **DMARC:** Start with `p=none`, review aggregate reports (`rua=`), then enforce `p=quarantine` / `p=reject`

## 2. Microsoft Entra ID & MFA Hardening Checklist
1. **Enforce MFA for all users** via Security Defaults or Conditional Access (prefer phishing-resistant MFA / Authenticator number matching for admins).
2. **Block legacy authentication protocols** (POP, IMAP, SMTP AUTH, Basic Auth) in Exchange Online & Conditional Access.
3. **Restrict Global Administrator roles** to dedicated admin accounts (separate from daily email accounts) and maintain at least one break-glass emergency account.
4. **Disable external auto-forwarding** in Exchange Online outbound spam policies to prevent silent data exfiltration.
5. **Verify unified audit logging** is enabled and review risky sign-ins weekly.
