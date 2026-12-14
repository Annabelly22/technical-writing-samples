# Standard Operating Procedure Sample

## Security Incident Response SOP

This sample demonstrates formal process documentation for a security incident response procedure. It includes defined roles, decision trees, escalation paths, and compliance considerations.

**Documentation Type:** Standard Operating Procedure (SOP)
**Audience:** Security Operations Center (SOC) analysts, IT managers, compliance officers
**Skills Demonstrated:** Process documentation, compliance writing, decision logic, traceability

---

# SOP-SEC-001: Security Incident Response Procedure

| Document Information | |
|---------------------|--|
| **Document ID** | SOP-SEC-001 |
| **Version** | 2.3 |
| **Effective Date** | January 15, 2024 |
| **Last Reviewed** | January 10, 2024 |
| **Next Review** | July 15, 2024 |
| **Owner** | Chief Information Security Officer (CISO) |
| **Classification** | Internal Use Only |

---

## 1. Purpose

This procedure establishes a standardized approach for detecting, responding to, and recovering from security incidents. It ensures consistent handling across all incident types while meeting regulatory requirements under NIST SP 800-61 and SOC 2 Type II controls.

---

## 2. Scope

This SOP applies to:
- All employees, contractors, and third-party vendors with access to company systems
- All company-owned and managed IT assets
- Cloud services and SaaS applications under company control
- Customer data processed or stored by the company

**Out of Scope:**
- Physical security incidents (see SOP-PHY-003)
- HR-related investigations without technical components

---

## 3. Definitions

| Term | Definition |
|------|------------|
| **Security Incident** | Any event that compromises the confidentiality, integrity, or availability of information assets |
| **Security Event** | An observable occurrence relevant to security (not all events are incidents) |
| **Indicator of Compromise (IoC)** | Forensic artifact suggesting a system has been breached |
| **Mean Time to Detect (MTTD)** | Average time between incident occurrence and detection |
| **Mean Time to Respond (MTTR)** | Average time between detection and containment |

---

## 4. Roles and Responsibilities

### 4.1 Incident Response Team (IRT)

| Role | Responsibilities |
|------|-----------------|
| **Incident Commander** | Overall coordination, executive communication, final decisions on containment/recovery |
| **Lead Analyst** | Technical investigation, evidence collection, root cause analysis |
| **Communications Lead** | Internal/external communications, customer notification, regulatory reporting |
| **Legal Liaison** | Legal review, breach notification requirements, law enforcement coordination |

### 4.2 Supporting Roles

| Role | Responsibilities |
|------|-----------------|
| **SOC Analysts** | 24/7 monitoring, initial triage, escalation |
| **System Administrators** | Execute containment actions, provide system access and logs |
| **Business Unit Owners** | Business impact assessment, recovery prioritization |
| **Executive Sponsor** | Resource approval, media response, board communication |

---

## 5. Incident Severity Classification

### 5.1 Severity Matrix

| Severity | Criteria | Response Time | Example |
|----------|----------|---------------|---------|
| **Critical (P1)** | Active data exfiltration, ransomware execution, complete system compromise | Immediate (< 15 min) | Active attacker in production, customer data breach |
| **High (P2)** | Confirmed unauthorized access, malware detected, significant service disruption | < 1 hour | Compromised admin credentials, lateral movement detected |
| **Medium (P3)** | Suspicious activity requiring investigation, policy violation | < 4 hours | Failed login anomalies, unauthorized software installation |
| **Low (P4)** | Minor security events, false positives requiring documentation | < 24 hours | Phishing email reported (not clicked), routine policy exception |

### 5.2 Severity Escalation Triggers

Escalate to higher severity if:
- Incident scope expands beyond initial assessment
- Regulated data (PII, PHI, PCI) is confirmed affected
- Multiple systems are compromised
- Attacker persistence mechanisms are discovered
- Media or regulatory attention is imminent

---

## 6. Incident Response Phases

### Phase 1: Detection and Identification

**Objective:** Confirm a security incident has occurred and gather initial information.

**Steps:**

1. **Receive alert or report**
   - Source: SIEM, EDR, user report, threat intelligence feed
   - Log receipt time in incident tracking system

2. **Perform initial triage**
   - Verify the alert is not a false positive
   - Gather basic information: affected systems, users, time of occurrence
   - Check for related alerts in the past 24 hours

3. **Classify severity**
   - Apply severity matrix (Section 5.1)
   - Document classification rationale

4. **Create incident ticket**
   - Use template INC-TEMPLATE-001
   - Assign unique incident ID
   - Set initial status: INVESTIGATING

**Decision Point:**

```
Is this a confirmed security incident?
├── YES → Proceed to Phase 2 (Containment)
├── NO, false positive → Document and close ticket
└── UNCERTAIN → Escalate to Lead Analyst within 30 minutes
```

---

### Phase 2: Containment

**Objective:** Limit the scope and impact of the incident.

**Immediate Containment (Short-term):**

| Action | When to Use | Authorization Required |
|--------|-------------|----------------------|
| Isolate affected host from network | Confirmed malware, active exfiltration | SOC Lead |
| Disable compromised user account | Credential theft, unauthorized access | SOC Lead |
| Block malicious IP/domain at firewall | Active C2 communication | SOC Lead |
| Shut down affected service | Critical system compromise | Incident Commander |
| Invoke business continuity plan | Widespread outage, ransomware | Executive Sponsor |

**Long-term Containment:**

1. Rebuild affected systems from known-good images
2. Apply emergency patches if vulnerability was exploited
3. Enhance monitoring on related systems
4. Implement additional access controls

**Evidence Preservation:**

Before any containment action:
1. Capture memory image (if feasible)
2. Create disk image or snapshot
3. Export relevant logs
4. Document system state with timestamps

> **Critical:** Evidence must be collected before containment actions that may alter system state. Chain of custody documentation is mandatory for potential legal proceedings.

---

### Phase 3: Eradication

**Objective:** Remove the threat from the environment.

**Steps:**

1. **Identify root cause**
   - Determine initial attack vector
   - Identify all compromised systems
   - Locate all persistence mechanisms

2. **Remove malicious artifacts**
   - Delete malware files and registry entries
   - Remove unauthorized user accounts
   - Revoke compromised credentials and tokens
   - Close exploited vulnerabilities

3. **Verify eradication**
   - Scan affected systems with updated signatures
   - Review logs for continued IoCs
   - Confirm no backdoors remain

**Validation Checklist:**

- [ ] All identified malware removed
- [ ] All compromised credentials rotated
- [ ] All exploited vulnerabilities patched
- [ ] All unauthorized access revoked
- [ ] No continued C2 communication observed (minimum 24 hours)

---

### Phase 4: Recovery

**Objective:** Restore systems to normal operation.

**Steps:**

1. **Restore from clean backups**
   - Verify backup integrity before restoration
   - Restore to isolated environment first for testing
   - Document restoration timestamp

2. **Rebuild if necessary**
   - Use hardened baseline images
   - Apply all current patches
   - Enable enhanced logging

3. **Gradual reintegration**
   - Reconnect to network in phases
   - Monitor closely for 72 hours minimum
   - Validate business functionality

4. **Confirm normal operations**
   - Business unit sign-off on functionality
   - Security team sign-off on monitoring
   - Update incident status: RECOVERED

---

### Phase 5: Post-Incident Activity

**Objective:** Learn from the incident and improve defenses.

**Timeline:**
- Preliminary report: Within 48 hours of recovery
- Full post-mortem: Within 2 weeks of recovery
- Lessons learned meeting: Within 3 weeks of recovery

**Post-Incident Report Contents:**

1. Executive summary
2. Incident timeline (detection to recovery)
3. Root cause analysis
4. Business impact assessment
5. Response effectiveness evaluation
6. Recommendations for improvement
7. Action items with owners and deadlines

**Metrics to Track:**

| Metric | Target | Purpose |
|--------|--------|---------|
| Mean Time to Detect (MTTD) | < 1 hour | Detection effectiveness |
| Mean Time to Respond (MTTR) | < 4 hours | Response efficiency |
| Mean Time to Recover | < 24 hours | Recovery capability |
| Incidents by vector | — | Trend analysis |
| False positive rate | < 10% | Alert quality |

---

## 7. Communication Guidelines

### 7.1 Internal Communication

| Severity | Notify Immediately | Update Frequency |
|----------|-------------------|------------------|
| Critical | CISO, CTO, CEO, Legal, PR | Every 30 minutes |
| High | CISO, IT Director, affected BU leads | Every 2 hours |
| Medium | Security Manager, affected BU leads | Daily |
| Low | Security team only | As needed |

### 7.2 External Communication

| Stakeholder | When to Notify | Owner |
|-------------|---------------|-------|
| Affected customers | Confirmed PII/data breach | Communications Lead |
| Regulators | Per regulatory requirements (see Section 8) | Legal Liaison |
| Law enforcement | Criminal activity, nation-state actor | Legal Liaison |
| Cyber insurance | Potential claim, ransomware | CFO |
| Media | Only after executive approval | PR/Communications |

---

## 8. Regulatory Notification Requirements

| Regulation | Trigger | Timeline | Authority |
|------------|---------|----------|-----------|
| GDPR (EU) | Personal data breach affecting EU residents | 72 hours from awareness | Supervisory Authority |
| CCPA (California) | Breach of unencrypted personal information | "Without unreasonable delay" | California AG |
| HIPAA (US Healthcare) | Unsecured PHI breach | 60 days (individuals), annual (HHS) | HHS OCR |
| PCI DSS | Cardholder data compromise | Immediately | Card brands, acquiring bank |
| SEC (Public companies) | Material cybersecurity incident | 4 business days | SEC |

> **Note:** Always consult Legal before making any external notification. Notification requirements vary by jurisdiction and incident type.

---

## 9. Documentation Requirements

All incidents must be documented with:

- Unique incident identifier
- Date and time of detection (UTC)
- Date and time of occurrence (if known)
- Detection method/source
- Affected systems and data
- Severity classification and justification
- All actions taken with timestamps
- Personnel involved
- Evidence collected (with chain of custody)
- Root cause determination
- Business impact assessment
- Lessons learned and recommendations

**Retention:** Incident records must be retained for a minimum of 7 years.

---

## 10. Related Documents

| Document ID | Title |
|-------------|-------|
| POL-SEC-001 | Information Security Policy |
| SOP-SEC-002 | Vulnerability Management Procedure |
| SOP-SEC-003 | Forensic Evidence Handling |
| SOP-PHY-003 | Physical Security Incident Response |
| INC-TEMPLATE-001 | Incident Report Template |
| PLA-BCP-001 | Business Continuity Plan |

---

## 11. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 2.3 | 2024-01-15 | A. Otutu | Added SEC 4-day rule, updated severity matrix |
| 2.2 | 2023-07-01 | J. Smith | Added CCPA notification requirements |
| 2.1 | 2023-01-15 | A. Otutu | Updated communication matrix, added metrics |
| 2.0 | 2022-07-01 | J. Smith | Major revision for NIST 800-61 alignment |
| 1.0 | 2021-01-01 | M. Johnson | Initial release |

---

## 12. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Author | Annabel Otutu | | |
| Reviewer | | | |
| Approver (CISO) | | | |
