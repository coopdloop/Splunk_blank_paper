# Phase 2c: Tagging Strategy & Taxonomy

**Phase**: 2 of 4 (Part 3)
**Duration**: Weeks 3-4 (concurrent with 2a & 2b)
**Time Commitment**: 3-4 hours
**Skill Level**: Beginner-Intermediate

## Goal

Create a tagging taxonomy and apply tags to events. Tags are labels that help you organize and find events quickly.

Example:
```
Instead of: index=netfw action=allow src_ip=192.* OR src_ip=10.*
With tags: tag=traffic_allowed tag=internal
```

Tags are more intuitive and let you search by business concepts instead of field values.

## Why This Matters

Tags enable:
- **Fast Search**: Find related events without complex queries
- **Consistency**: Same concept has same tag everywhere
- **Cross-index**: Tag similar events across different indexes
- **Business Language**: Use business terms, not technical field names
- **Compliance**: Tag data for compliance requirements (PCI, HIPAA, etc.)

## Outputs of This Phase

1. ✅ Tag taxonomy (all tags, their definitions, hierarchy)
2. ✅ Tagging rules (which events get which tags?)
3. ✅ Tag coverage report (% of events tagged)
4. ✅ Tag search examples (how to use tags?)

## Understanding Tags in Splunk

Tags are metadata you can apply to events. When you tag an event with `traffic_allowed`, you can later search with:

```spl
tag=traffic_allowed
```

Instead of:

```spl
(index=netfw action="allow") OR (index=netops action="allowed") OR ...
```

## Step 1: Design Tag Taxonomy (60 minutes)

Create categories of tags. Common categories:

### 1. **Business Domain Tags**
What area of the business?
- `network` - Network operations
- `security` - Security events
- `identity` - Authentication/identity
- `infrastructure` - Servers, storage, compute
- `application` - Application-specific

### 2. **Data Source Tags**
Where does the data come from?
- `firewall` - From firewall appliances
- `network_device` - From routers/switches
- `endpoint` - From user computers/servers
- `active_directory` - From AD/identity system
- `syslog` - From syslog-based sources
- `cloud` - From cloud services

### 3. **Action/Outcome Tags**
What happened?
- `allowed` - Action was allowed
- `blocked` - Action was blocked
- `denied` - Action was denied
- `success` - Operation succeeded
- `failure` - Operation failed
- `change` - Configuration or data changed
- `error` - Error occurred
- `warning` - Warning condition

### 4. **Risk/Severity Tags**
How important?
- `critical` - Critical severity
- `high_risk` - High risk event
- `medium_risk` - Medium risk event
- `low_risk` - Low risk event
- `suspicious` - Potentially malicious
- `anomaly` - Unusual/unexpected event

### 5. **Compliance/Regulatory Tags**
What compliance framework?
- `pci` - PCI DSS relevant
- `hipaa` - HIPAA relevant
- `sox` - SOX relevant
- `gdpr` - GDPR relevant
- `audit_required` - Needs to be audited
- `sensitive_data` - Contains sensitive information

### 6. **Technical Tags**
Technical classification?
- `internal` - Internal traffic/users
- `external` - External traffic/users
- `malformed` - Data quality issue
- `enriched` - Data has been enriched
- `high_volume` - High volume event type
- `rare` - Rarely occurring event

### 7. **Event Type Tags**
What category of event?
- `authentication` - Login/auth events
- `network_flow` - Network traffic
- `config_change` - Configuration change
- `malware` - Malware-related
- `access_control` - Permission/access changes
- `performance` - Performance metrics

## Step 2: Create Tag Mapping (60 minutes)

Map event types to tags. Create a matrix:

| Event Type | Domain | Source | Action | Risk | Compliance | Technical | Category |
|---|---|---|---|---|---|---|---|
| login_success | identity | active_directory | success | low_risk | audit_required | internal | authentication |
| login_failure | identity | active_directory | failure | medium_risk | audit_required | internal | authentication |
| privilege_escalation | identity | syslog | change | high_risk | audit_required | internal | access_control |
| traffic_allowed | network | firewall | allowed | low_risk | - | - | network_flow |
| traffic_blocked | network | firewall | blocked | medium_risk | audit_required | - | network_flow |
| malware_detected | security | firewall | blocked | critical | - | - | malware |
| password_change | identity | active_directory | change | low_risk | audit_required | - | authentication |
| config_change | network | firewall | change | high_risk | audit_required | - | config_change |
| process_start | infrastructure | syslog | change | low_risk | - | - | performance |
| file_access | security | syslog | access | medium_risk | audit_required | - | access_control |

## Step 3: Create Tagging Rules (90 minutes)

For each combination of tags, create a Splunk tagging rule. In Splunk, you do this in:

**Settings → Tags**

Or with SPL, you can tag events inline:

```spl
index=netauth status="success" event_type IN (login, authentication)
| tag authentication
| tag success
| tag internal
| tag low_risk
| tag audit_required
```

**Create tagging rules for key event types:**

### netauth Tagging Rules

```spl
# Rule 1: Successful logins
index=netauth status="success" event_type IN (login, authentication)
| tag authentication tag=success tag=internal tag=low_risk tag=audit_required

# Rule 2: Failed logins
index=netauth status="failure" event_type IN (login, authentication)
| tag authentication tag=failure tag=internal tag=medium_risk tag=audit_required

# Rule 3: MFA events
index=netauth "MFA" OR "mfa" OR "2fa" OR "totp"
| tag authentication tag=internal tag=audit_required

# Rule 4: Privilege changes
index=netauth user AND (privilege OR role) AND (added OR removed OR changed)
| tag access_control tag=change tag=internal tag=high_risk tag=audit_required

# Rule 5: Password changes
index=netauth "password" AND ("changed" OR "reset" OR "updated")
| tag authentication tag=change tag=internal tag=low_risk tag=audit_required
```

### netfw Tagging Rules

```spl
# Rule 1: Traffic allowed
index=netfw action="allow" OR disposition="allow"
| tag network_flow tag=allowed tag=audit_required

# Rule 2: Traffic blocked
index=netfw action="deny" OR action="drop" OR disposition="block"
| tag network_flow tag=blocked tag=audit_required

# Rule 3: Internal traffic
index=netfw (src_ip=192.168.* OR src_ip=10.*)
| tag technical tag=internal

# Rule 4: External traffic
index=netfw NOT (src_ip=192.168.* OR src_ip=10.* OR src_ip=172.16.*)
| tag technical tag=external

# Rule 5: Threats/Malware
index=netfw ("threat" OR "malware" OR "intrusion" OR "attack" OR severity="critical")
| tag malware tag=critical tag=suspicious tag=audit_required

# Rule 6: High volume traffic
index=netfw bytes > 1000000
| tag technical tag=high_volume
```

### osnix Tagging Rules

```spl
# Rule 1: SSH access
index=osnix "ssh" AND "Accepted" OR "publickey"
| tag authentication tag=success tag=internal tag=audit_required

# Rule 2: Privilege escalation
index=osnix ("sudo" OR "su " OR "privilege" OR "escalation")
| tag access_control tag=change tag=internal tag=high_risk tag=audit_required tag=suspicious

# Rule 3: Process execution
index=osnix "started" AND process
| tag performance tag=internal

# Rule 4: File access
index=osnix "file" AND ("accessed" OR "opened" OR "permission denied")
| tag access_control tag=internal

# Rule 5: System errors
index=osnix severity="ERROR" OR level="ERROR"
| tag infrastructure tag=error tag=warning
```

### netops Tagging Rules

```spl
# Rule 1: Link state changes
index=netops ("link up" OR "link down" OR "interface" AND ("up" OR "down"))
| tag network tag=change tag=internal

# Rule 2: High severity events
index=netops severity="critical" OR severity="high"
| tag network tag=high_risk tag=audit_required

# Rule 3: Configuration changes
index=netops "configuration" AND ("changed" OR "updated" OR "modified")
| tag network tag=change tag=config_change tag=high_risk tag=audit_required

# Rule 4: Performance events
index=netops ("CPU" OR "memory" OR "utilization" OR "bandwidth")
| tag network tag=performance tag=infrastructure
```

## Step 4: Document Tagging Rules (45 minutes)

Create a file: `templates/tagging-rules.md`

```markdown
# Tagging Rules

## Overview
Total tag categories: 7
Total unique tags: 45
Coverage goal: 95% of events tagged

## Tag Hierarchy

### Domain Tags (mutually exclusive - pick ONE)
- network - Network operations data
- security - Security-focused events
- identity - Authentication/authorization
- infrastructure - System/compute
- application - Application-specific

### Source Tags (can apply multiple)
- firewall
- network_device
- endpoint
- active_directory
- syslog
- cloud

### Action Tags (mutually exclusive)
- allowed
- blocked
- success
- failure
- change

### Risk Tags (pick ONE)
- critical
- high_risk
- medium_risk
- low_risk

### Compliance Tags (can apply multiple)
- pci
- hipaa
- sox
- gdpr
- audit_required
- sensitive_data

### Technical Tags (can apply multiple)
- internal
- external
- malformed
- enriched
- high_volume

### Event Category Tags (mutually exclusive)
- authentication
- network_flow
- config_change
- malware
- access_control
- performance

## Rules and Best Practices

1. **Domain Tag**: Always apply exactly ONE domain tag
2. **Source Tags**: Apply as many as relevant
3. **Action Tag**: Usually ONE (allowed, blocked, success, failure)
4. **Risk Tag**: Apply exactly ONE based on severity
5. **Compliance Tags**: Apply if relevant to compliance
6. **Technical Tags**: Apply as many as relevant
7. **Event Category**: Apply based on event type

### Example: Successful Login
```
Domain: identity
Source: active_directory
Action: success
Risk: low_risk
Compliance: audit_required
Event Category: authentication
```

Tags: `identity`, `active_directory`, `success`, `low_risk`, `audit_required`, `authentication`

## Tagging Rules Documentation

### Rule: Successful Authentications
**ID**: TAG_AUTH_001
**Query**:
```spl
index=netauth OR index=osnix
(status="success" AND event_type="authentication")
OR ("Accepted" AND "publickey")
```
**Tags**: authentication, success, audit_required
**Frequency**: 60%+ of identity index
**Owner**: Security Team
**Last Updated**: October 2025

... (continue for all major tagging rules)
```

## Step 5: Create Tag Reference (30 minutes)

Build a quick reference for analysts:

```markdown
# Quick Tag Reference

## I want to find...

### Security Incidents
```spl
tag=security (tag=suspicious OR tag=high_risk OR tag=critical)
```

### Successful Logins
```spl
tag=authentication tag=success
```

### Failed Login Attempts
```spl
tag=authentication tag=failure
```

### Privilege Changes
```spl
tag=access_control tag=change tag=high_risk
```

### Network Traffic Denied
```spl
tag=network_flow tag=blocked
```

### Configuration Changes
```spl
tag=config_change tag=high_risk
```

### Audit-Required Events
```spl
tag=audit_required
```

### PCI-Relevant Events
```spl
tag=pci
```

### Internal Traffic Only
```spl
tag=technical tag=internal
```

### Data Quality Issues
```spl
tag=malformed
```

### Malware Detections
```spl
tag=malware tag=critical
```
```

## Step 6: Tag Coverage Analysis (30 minutes)

Run queries to see what percentage of events are tagged:

```spl
index=netops OR index=netauth OR index=osnix OR index=netfw
| stats count by tag
| stats sum(count) as total
| eval coverage=round(total/[| stats count], 2)*100
```

Track coverage goals:

| Index | Current Coverage | Target | Owner | Deadline |
|---|---|---|---|---|
| netops | 60% | 95% | [person] | Week 4 |
| netauth | 85% | 95% | [person] | Week 3 |
| osnix | 40% | 95% | [person] | Week 4 |
| netfw | 95% | 95% | [person] | Week 3 |

## Step 7: Create Tag Search Dashboard (Optional)

Create a simple dashboard showing tag coverage:

```xml
<dashboard>
  <label>Tag Coverage by Index</label>
  <row>
    <panel>
      <title>Tag Coverage %</title>
      <chart>
        <search>
          <query>index=netops OR index=netauth OR index=osnix OR index=netfw
| stats count by index, tag
| stats count by index
| eval coverage=round(count/[| stats count], 2)*100</query>
          <earliest>-30d@d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
      </chart>
    </panel>
  </row>
</dashboard>
```

## Deliverables Checklist

By end of Phase 2c (Tagging Strategy), you should have:

- [ ] Complete tag taxonomy documented
- [ ] 7 tag categories defined
- [ ] 40+ tags created
- [ ] Tagging rules created for major event types
- [ ] Tag coverage analysis complete
- [ ] Quick reference guide for analysts
- [ ] Tag hierarchy documented

## Best Practices for Tags

1. **Keep it Simple**: 40-50 tags max, or tagging becomes burden
2. **Be Consistent**: Same concept = same tag, always
3. **Avoid Overlap**: Use hierarchy (domain is top-level, not action)
4. **Document Everything**: Why does this tag exist?
5. **Review Quarterly**: Add/remove tags as needs evolve
6. **Measure Coverage**: Track % of events tagged
7. **Make it Searchable**: Tags should help analysts find data faster

## Tag Naming Conventions

- Use lowercase, underscores between words
- Be specific: `high_risk` not `important`
- Use active voice when possible: `allowed` not `was_allowed`
- Domain should come first: `network_critical` not `critical_network`
- Avoid abbreviations unless well-known: `pci` OK, `pcd` not OK

## Next Steps

Once you complete tagging strategy:
1. ✅ You've classified and tagged your data
2. ⏭️ Move to Phase 3: [05-data-models.md](05-data-models.md)
3. In Phase 3: Build accelerated data models

---

**Tip**: Tags are searchable in Splunk's UI - click "All Tags" in the left sidebar to explore. Use this to find and test your tags!
