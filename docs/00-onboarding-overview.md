# Splunk Data Onboarding Overview

**Audience**: All skill levels
**Time**: 15-20 minutes to read
**Goal**: Understand the big picture and why we're doing this work

## The Problem

You have data flowing into four Splunk indexes:
- **netops** - Network operations data
- **netauth** - Network authentication events
- **osnix** - Operating system/Unix events
- **netfw** - Network firewall events

**Current state**: Raw data, minimal organization, unknown quality

**Goals we're solving for**:
1. Know what data you have (what fields, what sources, what volume)
2. Classify events consistently (what is this event telling us?)
3. Tag data intelligently (domain, source, risk level, etc.)
4. Enable faster analysis (accelerated data models)
5. Detect quality issues (malformed data, wrong index, missing fields)
6. Monitor ongoing health (continuous quality tracking)

## Core Concepts (For Beginners)

### What is an Event?
A single log entry or record in Splunk. Example:
```
Oct 31 12:45:22 firewall01 blocked connection from 192.168.1.100 to 10.0.0.50 port 443
```

### What is an Index?
A database-like container where events are stored. We're working with:
- `netops` - operations and infrastructure
- `netauth` - authentication and identity
- `osnix` - system logs
- `netfw` - firewall activity

### What are Fields?
The extracted data points from events. Example:
```
Log Entry: "192.168.1.100 denied access to resource admin_console"
Fields extracted:
  - src_ip = 192.168.1.100
  - action = denied
  - resource = admin_console
```

### What is an Event Type?
A classification/label for similar events. Examples:
- "failed_login" event type
- "port_scan" event type
- "system_startup" event type

Why it matters: Different event types have different important fields and require different analysis.

### What are Tags?
Labels you apply to events for organization. Examples:
- **Domain tags**: "security", "network", "infrastructure"
- **Source tags**: "firewall", "ad_server", "endpoint"
- **Risk tags**: "high_risk", "low_risk", "medium_risk"
- **Compliance tags**: "pci", "hipaa", "sox"

Why it matters: Tags let you find related events quickly. Instead of remembering field values, you tag events.

### What is a Data Model?
A structured definition of how to organize and access data. It includes:
- Which fields belong together
- How fields relate to each other
- Calculated fields (fields derived from other fields)
- Performance optimizations (acceleration)

Why it matters: Data models make searches faster and more intuitive. Instead of writing complex queries, users build visualizations from the data model.

## The Four Phases

### Phase 1: Discovery & Profiling (Weeks 1-2)
**Goal**: Understand the data you have

**Activities**:
- Count events by index, source, sourcetype
- Identify top fields in each index
- Understand data volume and growth
- Document data sources and their characteristics

**Output**: A document describing what's in each index

**Effort**: 5-10 hours

**Examples**:
- "netfw has 2.5M events/day from 3 firewalls with 45 unique fields"
- "netops has 500K events/day but 80% are from syslog with low cardinality"

---

### Phase 2: Classification & Tagging (Weeks 3-4)
**Goal**: Classify events and create organization system

**Activities**:
1. Define event types (what categories of events exist?)
2. Create tag taxonomy (what labels do we want to use?)
3. Document field mappings (which fields represent what?)
4. Apply tags to events

**Output**:
- Event type catalog
- Tag taxonomy document
- Tagging rules (which events get which tags)

**Effort**: 15-20 hours

**Examples**:
- Event types in netauth: "login_attempt", "password_change", "account_lockout"
- Tags for netfw events: "blocked", "allowed", "internal", "external", "high_volume"
- Field mapping: "src_ip" in some sources is called "source_ip" in others

---

### Phase 3: Data Modeling (Weeks 5-6)
**Goal**: Create accelerated data models for fast analysis

**Activities**:
1. Create Splunk data models for each index
2. Define event types in data models
3. Add calculated fields (derived data)
4. Enable acceleration for performance

**Output**:
- Four accelerated data models (one per index)
- Data model documentation
- Calculated field definitions

**Effort**: 10-15 hours

**Why it matters**:
- Users can create dashboards without knowing SPL
- Searches run 10-100x faster
- Consistent field naming across different sources

---

### Phase 4: Quality Framework (Weeks 7-8)
**Goal**: Detect and monitor data quality issues

**Activities**:
1. Define quality metrics (what does "good" data look like?)
2. Create detection queries (find bad data)
3. Build quality dashboard
4. Set up alerts for critical issues

**Quality checks**:
- **Completeness**: Required fields present?
- **Correctness**: Values in expected format/range?
- **Consistency**: Same data in same field names?
- **Timeliness**: Events arriving on schedule?
- **Uniqueness**: Duplicate events?
- **Routing**: Events in correct index?

**Output**:
- Quality scoring dashboard
- List of quality issues with severity
- Remediation steps for common issues

**Effort**: 15-20 hours

## Success Looks Like

### By End of Phase 1
You can answer: "What data do we have and where is it?"
```
- netfw: 2.5M/day, 50 fields, from 3 sources
- netops: 500K/day, 35 fields, from syslog
- netauth: 1M/day, 25 fields, from AD and radius
- osnix: 3M/day, 40 fields, from 200+ servers
```

### By End of Phase 2
You can answer: "What kind of events are these and how are they organized?"
```
- netfw has 5 event types: blocked_conn, allowed_conn, policy_change, etc.
- All events tagged with: source, domain, risk_level, compliance_tag
- Fields standardized across similar event types
```

### By End of Phase 3
You can answer: "How do I build analysis without writing complex queries?"
```
- Users build dashboards from data models
- Searches run in <1 second instead of minutes
- New analysts can find what they need
```

### By End of Phase 4
You can answer: "Is our data healthy? What's broken?"
```
- Real-time quality score visible on dashboard
- Alerts fire when quality drops below threshold
- Automatically detect events in wrong index
- List of malformed events awaiting remediation
```

## Key Differences by Index

### netops (Network Operations)
- Likely mix of: syslog, SNMP, netflow data
- Key concern: Volume and cardinality
- Event types: link_up/down, interface_error, config_change

### netauth (Authentication)
- Likely from: Active Directory, RADIUS, VPN
- Key concern: Field consistency (different sources name things differently)
- Event types: login_success, login_failure, mfa_challenge, password_change

### osnix (Operating System)
- Likely from: syslog, Windows Event Logs, application logs
- Key concern: Cardinality (many different hosts, process names)
- Event types: process_start, login, privilege_escalation, file_access

### netfw (Firewall)
- Likely from: firewall appliances (Palo Alto, Fortinet, Check Point, etc.)
- Key concern: High volume, consistent field mapping
- Event types: traffic_allowed, traffic_blocked, policy_change

## Common Challenges & How We Address Them

| Challenge | How We Solve It |
|-----------|-----------------|
| **"Don't know what data we have"** | Phase 1 profiling queries show exactly what's in each index |
| **"Field names are inconsistent"** | Phase 2 field mapping standardizes across sources |
| **"Can't find data quickly"** | Phase 3 data models and tags enable rapid search |
| **"Data quality issues hidden"** | Phase 4 quality framework surfaces issues automatically |
| **"Too much data to analyze"** | Data models accelerate queries, enabling real-time dashboards |
| **"New team members lost"** | Event type and tag documentation guides new analysts |

## Roles & Who Does What

### Data Analyst (You?)
- Lead the profiling work
- Document event types and fields
- Create tagging rules
- Monitor quality metrics

### System Administrator
- Create data models in Splunk
- Configure field extraction improvements
- Enable data model acceleration
- Set up dashboards

### Leadership
- Define quality thresholds
- Allocate time/resources
- Approve taxonomy decisions
- Set business priorities

## Time & Resource Estimate

**Total Time**: 8 weeks, ~50-60 hours of work
**Team Size**: 1-2 people can lead this
**Splunk Skill Level**: Intermediate (can write SPL, understand indexes)

**Typical Weekly Effort**:
- Phase 1 & 2: 10-15 hours/week
- Phase 3: 5-10 hours/week (more admin-intensive)
- Phase 4: 10-15 hours/week

## What You'll Get

**Tangible Outcomes**:
1. ✅ Data inventory document (what's where?)
2. ✅ Event type catalog (what are these events?)
3. ✅ Tag taxonomy (how do we organize?)
4. ✅ Field mappings (standard field names)
5. ✅ 4 Accelerated data models
6. ✅ Quality scorecard dashboard
7. ✅ Misrouted event detection
8. ✅ Malformed event detection
9. ✅ Automation scripts
10. ✅ Documentation & runbooks

**Intangible Outcomes**:
- Confidence in data quality
- Faster investigations (accelerated searches)
- Easier onboarding of new team members
- Better visibility for compliance/audit
- Foundation for advanced analytics

## Next Steps

1. **Decide on team**: Who will lead this?
2. **Pick a start date**: Week of __________?
3. **Read the Phase 1 guide**: [01-index-profiling.md](01-index-profiling.md)
4. **Run first profiling query**: Takes 10 minutes
5. **Schedule kick-off meeting**: Align on success metrics

## Questions This Guide Answers

By the end of all 4 phases, you'll know:

- ✅ How much data is in each index?
- ✅ Where does the data come from?
- ✅ What fields does each type of event have?
- ✅ Which events are similar and should be grouped?
- ✅ What should we name/tag these events?
- ✅ How do we ensure consistency across sources?
- ✅ Are we missing any critical fields?
- ✅ How fast can we search this data?
- ✅ How do we know if data is good?
- ✅ What data is in the wrong index?
- ✅ Which events are malformed/incomplete?
- ✅ How do we monitor quality ongoing?
- ✅ How do we onboard new analysts?

---

**Ready to get started?**

Move to [01-index-profiling.md](01-index-profiling.md) to begin Phase 1.
