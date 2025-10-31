# Phase 2a: Field Discovery & Standardization

**Phase**: 2 of 4 (Part 1)
**Duration**: Weeks 3-4
**Time Commitment**: 4-6 hours
**Skill Level**: Intermediate

## Goal

Identify all fields across all indexes and standardize field naming. Before you can classify events, you need to understand:
- What fields exist in each index?
- Which fields represent the same concept?
- How should we standardize naming?
- Which fields are critical vs optional?

## Why This Matters

Field inconsistency is the #1 barrier to effective data analysis. Example:

```
netauth has: src_ip, dest_ip
netfw has: source_ip, destination_ip
osnix has: source, destination
```

Same concept, three different names! This phase fixes that.

## Outputs of This Phase

1. ✅ Complete field catalog across all indexes
2. ✅ Field standardization mapping (what names to use)
3. ✅ Field cardinality analysis (uniqueness)
4. ✅ Critical fields list (required vs optional)
5. ✅ Field documentation (what each field means)

## Step-by-Step Walkthrough

### Step 1: Extract Complete Field List (30 minutes)

For each index, get all fields with their statistics:

```spl
index=netops
| fieldsummary
| table field, count, distinct_count, percentage
| sort - count
| export json
```

Do this for all four indexes: `netops`, `netauth`, `osnix`, `netfw`

**What to document**:
- Field name
- How often it appears (count, percentage)
- How many unique values (distinct_count)
- Data type (if you can infer: IP, number, text)

**Example output**:
```
field           count   distinct  %      type
host            499K    45        99%    string
source          400K    3         80%    string
_time           500K    500K      100%   timestamp
severity        350K    5         70%    string (low/medium/high)
src_ip          350K    25K       70%    ip
dest_ip         200K    15K       40%    ip
process_name    180K    500       36%    string
port            150K    1K        30%    number
```

### Step 2: Identify Field Patterns (20 minutes)

Look across all four indexes. Group fields by what they represent:

**IP Address Fields** (different names, same concept):
```
netops: src_ip, dest_ip
netauth: source_ip, destination_ip, client_ip
osnix: source, destination
netfw: srcip, dstip, sender, recipient
```

**Host Fields**:
```
netops: host, hostname
netauth: computer_name, hostname
osnix: host, system
netfw: firewall_name, appliance_host
```

**User Fields**:
```
netauth: user, username, user_account, account_name
osnix: user, username, uid
netfw: user (if user auth), account
```

**Action Fields**:
```
netfw: action, disposition, direction
netauth: status, result, outcome
osnix: severity, level
```

**Create a mapping table**:

| Concept | netops | netauth | osnix | netfw | Standard Name |
|---------|--------|---------|-------|-------|---------------|
| Source IP | src_ip | source_ip | source | srcip | src_ip |
| Dest IP | dest_ip | destination_ip | destination | dstip | dest_ip |
| Source Host | host | computer_name | host | firewall_name | src_host |
| User | - | user | user | user | user |
| Action | - | status | - | action | action |
| Port | port | - | port | port | port |

### Step 3: Determine Field Types (30 minutes)

For important fields, determine the data type:

```spl
index=netops src_ip=*
| stats count by src_ip
| table src_ip
| head 20
```

Look at the values. Ask:
- Is this an IP address? (format: xxx.xxx.xxx.xxx)
- Is this a number? (numeric only)
- Is this a domain? (contains dots or underscores)
- Is this a user account? (format varies)
- Is this free text? (any format)

**Document**:
```
Field          Type           Format/Example
src_ip         IP             192.168.1.100
dest_ip        IP             10.0.0.50
host           hostname       firewall01.local
port           integer        443, 80, 22
protocol       enumerated     tcp, udp, icmp
action         enumerated     allow, deny, drop
severity       enumerated     low, medium, high
message        text           Various - depends on source
user           string         jsmith, admin, system
timestamp      datetime       Oct 31 12:45:22
```

### Step 4: Identify Conflicts & Duplicates (15 minutes)

Find fields that exist in multiple indexes with inconsistent meanings:

Query to find field conflicts:

```spl
(index=netops OR index=netauth OR index=osnix OR index=netfw)
| fieldsummary
| stats count by field, index
| where count > 1
| sort field
```

**Example conflicts**:
```
Field: "status"
- In netauth: means login success/failure
- In netfw: means allow/deny
- In osnix: means exit code

Decision: Rename to be specific:
- netauth: login_status
- netfw: action_status
- osnix: process_status
```

### Step 5: Create Field Standardization Guide (45 minutes)

Create a CSV file: `templates/field-mapping.csv`

```csv
Index,Current_Field_Name,Proposed_Standard_Name,Data_Type,Description,Example_Values,Keep?,Notes
netops,src_ip,src_ip,IP,Source IP address,192.168.1.100,Yes,Matches across all indexes
netops,dest_ip,dest_ip,IP,Destination IP address,10.0.0.50,Yes,Matches across all indexes
netops,host,src_host,hostname,Source hostname,router01.local,Yes,Standard across indexes
netops,severity,severity,enum,Event severity,low|medium|high,Yes,Consistent already
netauth,source_ip,src_ip,IP,Client IP,192.168.1.100,Yes,Map to standard
netauth,computer_name,src_host,hostname,Computer name,WORKSTATION01,Yes,Map to standard
netauth,status,action,enum,Login result,success|failure,No,"Rename to action, map values"
osnix,source,src_ip,IP,Source IP,192.168.1.100,Yes,Map to standard
osnix,user,user,string,Unix user,root,Yes,Keep as-is
netfw,srcip,src_ip,IP,Source IP,192.168.1.100,Yes,Map to standard
netfw,action,action,enum,Firewall action,allow|deny|drop,Yes,Keep as-is
```

**Columns in the mapping**:
- **Index**: Which index this field is in
- **Current_Field_Name**: What it's called now
- **Proposed_Standard_Name**: What we'll rename it to
- **Data_Type**: IP, integer, string, enum, datetime
- **Description**: What the field represents
- **Example_Values**: What it looks like
- **Keep?**: Yes = rename/alias, No = drop/ignore
- **Notes**: Special handling needed?

### Step 6: Document Critical Fields (20 minutes)

Not all fields are equal. Identify which are critical for different purposes:

**Critical for Security Analysis**:
- src_ip, dest_ip, user, action, severity, port, protocol

**Critical for Operational Analysis**:
- host, sourcetype, timestamp, severity, status

**Critical for Compliance**:
- user, action, timestamp, source_host, resource, status

**Create a critical fields list**:

```markdown
# Critical Fields by Use Case

## All Indexes (Required in every event)
- _time (timestamp) - Essential for Splunk
- host - Which device/system?
- sourcetype - Where did data come from?

## For Security/Network Indexes (netfw, netops, netauth)
- src_ip - Source IP address
- dest_ip - Destination IP address (if applicable)
- action - What action was taken?
- user - Which user? (if applicable)
- severity - How important?

## For Operating System Index (osnix)
- host - Which server?
- process_name - What process?
- user - Which user?
- severity - How important?
- exit_code - Did it succeed?

## Optional but Valuable
- port - Destination port
- protocol - tcp/udp/icmp etc
- bytes_in/bytes_out - Data transfer amounts
- duration - How long did operation take?
- resource - What resource was accessed?
```

### Step 7: Identify Field Extraction Issues (20 minutes)

Look for fields that might not be properly extracted:

```spl
index=netops
| fieldsummary
| where percentage < 30
| table field, percentage, count
| sort percentage
```

These are fields that appear in < 30% of events. Questions:

- Should they appear more often? (extraction issue?)
- Are they optional? (OK to be sparse)
- Are they source-specific? (different sources don't have them)

**Example**:
```
Field: dest_port appears in only 15% of netops events
Investigation: Only traffic-based events have this
Decision: This is normal (netops also has non-traffic events like link_up/down)
Action: Document that dest_port is only for connection events
```

## Common Patterns & Standards

### Standard IP Field Names
```
src_ip        (source IP - preferred)
dest_ip       (destination IP - preferred)
client_ip     (for client connections)
server_ip     (for server-side events)
```

### Standard User Field Names
```
user          (the primary user)
src_user      (user on source)
dest_user     (user on destination)
account_name  (AD account)
uid           (Unix user ID)
```

### Standard Action Field Names
```
action        (preferred - allow, deny, drop, create, delete, etc)
status        (avoid - ambiguous)
result        (avoid - ambiguous)
outcome       (avoid - use action)
disposition   (firewall-specific)
```

### Standard Severity Field Names
```
severity      (preferred - low, medium, high, critical)
level         (use only if source doesn't support "severity")
priority      (avoid - different meaning in different contexts)
```

## Tools for Finding Fields

### Query to list all fields in an index
```spl
index=netops
| fieldsummary
| table field, percentage, distinct_count
| sort - percentage
```

### Query to compare fields across indexes
```spl
(index=netops OR index=netauth OR index=osnix OR index=netfw)
| fieldsummary
| stats count, distinct_count by field, index
| table field, index, count, distinct_count
| sort field
```

### Query to find high-cardinality fields
```spl
index=netops
| fieldsummary
| where distinct_count > 1000
| table field, distinct_count, percentage
| sort - distinct_count
```

## Deliverables Checklist

By end of Phase 2a (Field Discovery), you should have:

- [ ] Field list with statistics for all indexes
- [ ] Field mapping document (current → standard names)
- [ ] Critical fields list for each index
- [ ] Data type identification for major fields
- [ ] Documentation for any unusual fields
- [ ] Field conflict resolution documented
- [ ] Sample values for key fields documented

## Next Steps

Once you complete field discovery:
1. ✅ You understand what fields exist
2. ⏭️ Move to Phase 2b: [03-event-typing.md](03-event-typing.md)
3. In Phase 2b: Classify events (define event types)

## Appendix: Field Documentation Template

For each field, fill out this template:

```markdown
## Field: src_ip

**Index**: netops, netauth, osnix, netfw
**Data Type**: IP Address
**Cardinality**: High (25K+ unique values)
**Frequency**: 70-99% of events
**Standard Name**: src_ip (no change needed)

**Description**:
Source IP address for network traffic or connection events. Can be internal or external.

**Example Values**:
- 192.168.1.100 (internal)
- 10.0.0.50 (internal)
- 8.8.8.8 (external - Google DNS)

**Used In**:
- Network security analysis
- Threat investigation
- DDoS detection
- Traffic analysis

**Related Fields**:
- dest_ip (destination IP)
- src_port (source port)
- src_host (source hostname)

**Notes**:
- Always present in network events
- May be absent in system events
- Standardized across all indexes
```

---

**Tip**: Keep your field mapping document handy. You'll use it in Phase 3 (Data Models) and Phase 4 (Quality Checks).
