# Event Type Definition Template

Use this template to document each event type discovered in your indexes.

---

## Event Type: [NAME]

**Status**: ☐ Proposed | ☐ Confirmed | ☐ Implemented

**Last Updated**: [DATE]

### Basic Information

**Event Type ID**: [UNIQUE_ID]
- Example: netfw_001, netauth_traffic_allowed, osnix_process_fail

**Index**: [INDEX]
- Which index contains these events: netfw, netauth, osnix, netops, main, ib_dns_capture, ib_syslog

**Frequency**: [% of index or events/day]
- Example: "5% of events in netfw" or "50,000 events/day"

**Importance**: ☐ Critical | ☐ High | ☐ Medium | ☐ Low

### Description

[Clear, business-focused description of what this event represents]

**Example**: "A successful network traffic event - firewall allowed a connection between two hosts"

### Why This Event Type Matters

[Business impact and use cases]

Examples:
- Required for compliance audit
- Needed for security investigation
- Operational metric
- Indicates potential issue

### Detection

**Splunk Query**:
```spl
index=[INDEX]
| [conditions that identify this event type]
| stats count
```

**Keyword/Pattern Matching**:
```
Required keywords: [list keywords that must appear]
Optional keywords: [list keywords that may appear]
Exclude patterns: [patterns that rule this out]
```

**Example**:
```
Required: "traffic", "allowed"
Optional: "internal", "external"
Exclude: "blocked", "denied"
```

### Key Fields

Document which fields are present and important for this event type:

| Field Name | Type | Required? | Example Values | Notes |
|---|---|---|---|---|
| src_ip | IP | Yes | 192.168.1.100 | Source IP address |
| dest_ip | IP | Yes | 10.0.0.50 | Destination IP |
| protocol | enum | No | tcp, udp | Protocol used |
| action | enum | Yes | allow, deny | Action taken |
| user | string | No | jsmith | If user authentication present |

### Field Mappings

How is this field called in different sources?

| Concept | Field Names Across Sources |
|---------|---------------------------|
| Source IP | src_ip, source_ip, srcip, source_address |
| Destination IP | dest_ip, destination_ip, dstip, dest_address |
| User | user, username, account, account_name |
| Status | action, status, result, disposition |

**Standard Name Chosen**: [Which name to standardize on?]

### Critical Fields (Minimum to Exist)

To be classified as this event type, these fields MUST be present:
- [ ] [field 1]
- [ ] [field 2]
- [ ] [field 3]

### Optional Fields

These fields enhance analysis but are not required:
- [ ] [field 1]
- [ ] [field 2]

### Detection Rules

Write the SPL query that identifies this event type:

```spl
index=[INDEX]
[CONDITIONS]
```

**Test this query with**:
- Sample time range: Last 24 hours
- Expected count: [estimated number of events]
- Sample results: [show what results should look like]

### Example Raw Events

Copy 3-5 sample raw events from your data:

```
[Sample event 1 from _raw field]

[Sample event 2 from _raw field]

[Sample event 3 from _raw field]
```

### Field Extraction Examples

Show how key fields should be extracted:

```
Raw: "traffic from 192.168.1.100 to 10.0.0.50 on port 443 allowed"
Extracted fields:
  src_ip = 192.168.1.100
  dest_ip = 10.0.0.50
  port = 443
  action = allowed
```

### Tagging

What tags should this event type receive?

- [ ] Domain tag: [select one]
- [ ] Source tags: [select applicable]
- [ ] Action tags: [select one]
- [ ] Risk tag: [select one]
- [ ] Compliance tags: [select applicable]
- [ ] Technical tags: [select applicable]
- [ ] Category: [select one]

**Example**:
```
Domain: network
Source: firewall
Action: allowed
Risk: low_risk
Compliance: audit_required
Technical: internal
Category: network_flow
```

### Related Event Types

What other event types are similar or related?
- [Related event type 1] - How it differs
- [Related event type 2] - How it differs

**Example**:
- traffic_blocked - Same structure but action="block" instead of "allow"
- threat_detection - Similar but includes threat_name field

### Data Quality Expectations

What should we expect for this event type?

**Completeness**: [x]% of required fields present (target: 99%)

**Correctness**: [x]% of values in expected format (target: 99%)

**Frequency**: [Stable/Seasonal/Growing/Declining?]

### Known Issues

Document any known problems with this event type:

- **Issue 1**: Description
  - Impact: [Severity]
  - Workaround: [Temporary solution if any]
  - Status: [Open/In Progress/Resolved]
  - Owner: [Person responsible]
  - Due: [Target date]

### Data Quality Metrics

Set up these quality checks:

**Completeness Check**:
```spl
index=[INDEX]
| where [event_type_condition]
| stats count, count(eval(isnotnull(required_field))) as has_required_field
| eval completeness=round(has_required_field/count*100)
```

**Correctness Check**:
```spl
index=[INDEX]
| where [event_type_condition]
| stats count, count(eval(match(field, "regex"))) as valid
| eval correctness=round(valid/count*100)
```

### Special Handling

Any special considerations?

- [ ] Events may arrive out of order (out-of-order delivery)
- [ ] Events may be duplicated (deduplication needed?)
- [ ] Events may be truncated (need special parsing?)
- [ ] Events in multiple formats (need normalization?)
- [ ] Events from multiple vendors (need mapping?)

**Details**:
[Explain special handling needed]

### Evolution / Changes

Track how this event type definition evolves:

| Date | Change | Reason | Approved By |
|------|--------|--------|-------------|
| 2025-10-31 | Initial definition | Baseline | Alice Brown |
| | | | |

### Sign-Off

**Definition created by**: [Name], [Date]

**Reviewed by**: [Name], [Date]

**Approved by**: [Name], [Date]

**Last validated**: [Date]

### Next Steps

- [ ] Create detection query
- [ ] Test detection query with sample data
- [ ] Define field extraction rules
- [ ] Create data quality checks
- [ ] Add to event type catalog
- [ ] Communicate to team
- [ ] Monitor quality metrics

---

## Notes Section

Use this space for any additional information:

[Your notes here]

---

**Document Version**: 1.0
**Status**: [DRAFT/READY/DEPRECATED]
**Audience**: [Data team / Analysts / Everyone]
