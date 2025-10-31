# Phase 4b: Detecting Misrouted Data

**Phase**: 4 of 4 (Part 2)
**Duration**: Weeks 7-8 (concurrent with 4a)
**Time Commitment**: 3-4 hours
**Skill Level**: Intermediate

## Goal

Identify events that are in the wrong index. This happens when:
- Configuration sends data to wrong index
- Multiple data sources go to same index but some should be elsewhere
- Event type doesn't match index purpose

Example: Authentication event in netfw index (should be in netauth)

## Why This Matters

Misrouted data:
- ❌ Users can't find events they're looking for
- ❌ Inflates index sizes with irrelevant data
- ❌ Breaks analytics that expect certain event types
- ❌ Increases storage costs
- ❌ Complicates compliance and audit

## How to Detect Misrouting

### Approach 1: Signature Matching

Look for event signatures that don't belong:

```spl
# Authentication events in netfw index?
index=netfw
| where match(_raw, "(?i)(login|password|authentication|auth|user.*success|user.*failure)")
| stats count by source, sourcetype
```

### Approach 2: Field Pattern Analysis

Events have fields they shouldn't have:

```spl
# Process names in netfw (shouldn't be there)
index=netfw
| where isnotnull(process_name)
| stats count by process_name, source
```

### Approach 3: Event Type Classification

Use event types to detect wrong index:

```spl
# Classification-based detection
index=netfw
| eval event_classification=case(
    match(_raw, "(?i)login"), "authentication",
    match(_raw, "(?i)process"), "process_lifecycle",
    match(_raw, "(?i)(allow|deny|drop)"), "traffic",
    1, "unknown"
  )
| where event_classification NOT IN ("traffic", "threat", "vpn", "policy", "unknown")
| stats count by event_classification, source
```

## Step 1: Define Index Signatures (45 minutes)

For each index, define what events should be there:

### netfw (Firewall) Index

**Expected Event Types**:
- Traffic allowed/blocked
- Threat/malware detected
- VPN events
- Policy changes
- Application control

**Should NOT have**:
- User authentication (login success/failure) → belongs in netauth
- System process events → belongs in osnix
- Network device configuration → belongs in netops

**Detection Query**:
```spl
index=netfw
| eval looks_like_auth=if(
    match(_raw, "(?i)(login|password|authentication|failed.*authentication|successful.*login)"),
    1, 0),
  looks_like_process=if(
    match(_raw, "(?i)(process|pid|exit code|exec)"),
    1, 0),
  looks_like_netops=if(
    match(_raw, "(?i)(router|switch|link|interface|bgp|ospf|config.*change)"),
    1, 0)
| where looks_like_auth=1 OR looks_like_process=1 OR looks_like_netops=1
| stats count by looks_like_auth, looks_like_process, looks_like_netops, source, sourcetype
```

### netauth (Authentication) Index

**Expected Event Types**:
- Login success/failure
- MFA events
- Password changes
- Account lockouts
- Privilege/role changes

**Should NOT have**:
- Network traffic → belongs in netfw
- System processes → belongs in osnix
- Network device logs → belongs in netops

**Detection Query**:
```spl
index=netauth
| eval looks_like_traffic=if(
    match(_raw, "(?i)(allow|deny|drop|firewall|traffic)"),
    1, 0),
  looks_like_process=if(
    match(_raw, "(?i)(process|pid|exit code|cmd|bash)"),
    1, 0),
  looks_like_netops=if(
    match(_raw, "(?i)(interface|link|router|switch|bgp)"),
    1, 0)
| where looks_like_traffic=1 OR looks_like_process=1 OR looks_like_netops=1
| stats count by source, sourcetype
```

### osnix (Operating System) Index

**Expected Event Types**:
- Process start/stop
- User login (SSH)
- Privilege escalation
- File access
- System events (boot, shutdown)

**Should NOT have**:
- Network firewall traffic → belongs in netfw
- Authentication from AD → belongs in netauth
- Network device logs → belongs in netops

**Detection Query**:
```spl
index=osnix
| eval looks_like_fw_traffic=if(
    match(_raw, "(?i)(firewall|traffic allow|traffic deny|drop|palo|fortinet|checkpoint)"),
    1, 0),
  looks_like_ad_auth=if(
    match(_raw, "(?i)(active directory|ldap|kerberos|domain controller|\\\\dc\\d)"),
    1, 0),
  looks_like_netops=if(
    match(_raw, "(?i)(router|switch|bgp|ospf|interface|link.*up)"),
    1, 0)
| where looks_like_fw_traffic=1 OR looks_like_ad_auth=1 OR looks_like_netops=1
| stats count by source, sourcetype
```

### netops (Network Operations) Index

**Expected Event Types**:
- Link state changes
- Performance metrics
- Configuration changes
- Routing events (BGP, OSPF)
- Device errors

**Should NOT have**:
- Firewall traffic → belongs in netfw
- User authentication → belongs in netauth
- System processes → belongs in osnix

**Detection Query**:
```spl
index=netops
| eval looks_like_fw_traffic=if(
    match(_raw, "(?i)(traffic|allow|deny|drop|malware|threat)"),
    1, 0),
  looks_like_auth=if(
    match(_raw, "(?i)(login|password|auth|failed.*user|user.*success)"),
    1, 0),
  looks_like_process=if(
    match(_raw, "(?i)(process|pid|exit code|bash|sh)"),
    1, 0)
| where looks_like_fw_traffic=1 OR looks_like_auth=1 OR looks_like_process=1
| stats count by source, sourcetype
```

## Step 2: Run Misrouting Detection Queries (45 minutes)

Create queries to find misrouted events:

Save as `queries/misrouted-detection/all-indexes-misrouting.spl`:

```spl
# Comprehensive Misrouting Detection
# Find events in wrong index across all 4 indexes

| multikv
| search (
  (index=netfw AND (looks_like_auth=1 OR looks_like_process=1))
  OR
  (index=netauth AND (looks_like_traffic=1 OR looks_like_process=1))
  OR
  (index=osnix AND (looks_like_fw_traffic=1 OR looks_like_ad_auth=1))
  OR
  (index=netops AND (looks_like_fw_traffic=1 OR looks_like_auth=1 OR looks_like_process=1))
)
| stats count by index, source, sourcetype, misrouting_reason
| sort - count
```

Better approach - run separate query per index and save results:

```spl
# Run this for netfw
index=netfw earliest=-7d
| eval looks_like_auth=if(
    match(_raw, "(?i)(login failed|login success|password changed|authentication)"),
    1, 0),
  looks_like_process=if(
    match(_raw, "(?i)(process.*(started|stopped|failed)|pid.*\d|exit code)"),
    1, 0),
  looks_like_netops=if(
    match(_raw, "(?i)(router|switch|link (up|down)|interface (up|down)|bgp|ospf|config)"),
    1, 0)
| where looks_like_auth=1 OR looks_like_process=1 OR looks_like_netops=1
| fields source, sourcetype, looks_like_auth, looks_like_process, looks_like_netops
| eval misrouted_reason=case(
    looks_like_auth=1, "Authentication event - should be in netauth",
    looks_like_process=1, "Process event - should be in osnix",
    looks_like_netops=1, "Network ops event - should be in netops",
    1, "Other"
  )
| stats count as misrouted_count by source, sourcetype, misrouted_reason
| eval current_index="netfw"
| table current_index, source, sourcetype, misrouted_reason, misrouted_count
| sort - misrouted_count
```

## Step 3: Quantify Misrouting (30 minutes)

Calculate what percentage of each index is misrouted:

```spl
# netfw index: What % is misrouted?
index=netfw earliest=-7d
| stats count as total_netfw
| appendcols [
  search index=netfw earliest=-7d
  | where looks_like_auth=1 OR looks_like_process=1 OR looks_like_netops=1
  | stats count as misrouted_netfw
]
| eval misrouted_pct=round(misrouted_netfw/total_netfw*100, 2)
| table total_netfw, misrouted_netfw, misrouted_pct
```

Document findings:

```markdown
# Misrouting Analysis Results
Period: Last 7 days

## Summary
- netfw: 0.2% misrouted (5K out of 2.5M events)
  - Status: GOOD (below 2% threshold)

- netauth: 0.8% misrouted (8K out of 1M events)
  - Status: GOOD (below 2% threshold)

- osnix: 5% misrouted (175K out of 3.5M events)
  - Status: NEEDS ATTENTION (above 2% threshold)

- netops: 1.5% misrouted (7.5K out of 500K events)
  - Status: GOOD (below 2% threshold)

## Details by Index

### netfw Misrouting (5K events)
- 3K events look like authentication events
  - Source: syslog from VPN concentrator
  - Should be: netauth index
  - Root cause: VPN device sending both VPN and auth logs to netfw

- 2K events look like OS/process events
  - Source: syslog from unknown
  - Should be: osnix index
  - Root cause: Unknown source forwarding system logs

**Action**: Reconfigure VPN and identify unknown source

### netauth Misrouting (8K events)
- 5K events look like network traffic
  - Source: Radius server syslog
  - Should be: netfw index
  - Root cause: Radius server forwarding firewall logs

- 3K events look like OS events
  - Source: AD logs
  - Should be: osnix index
  - Root cause: AD sending system event logs mixed with auth

**Action**: Separate network traffic routing, review AD configuration

### osnix Misrouting (175K events)
- 80K events look like firewall traffic
  - Source: syslog from 192.168.1.50 (?)
  - Should be: netfw index
  - Root cause: Unknown firewall forwarding to syslog collector which sends to osnix

- 95K events look like AD authentication
  - Source: syslog from AD replication
  - Should be: netauth index
  - Root cause: AD replication events coming through syslog layer

**Action**: Investigate 192.168.1.50, separate AD auth from replication
```

## Step 4: Create Misrouting Dashboard (60 minutes)

Build a dashboard to monitor misrouting:

```xml
<dashboard>
  <label>Misrouting Detection</label>
  <description>Find events in the wrong index</description>

  <row>
    <panel>
      <title>Misrouting by Index (Last 7 Days)</title>
      <table>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d
   | where looks_like_auth=1 OR looks_like_process=1 OR looks_like_netops=1
   | stats count as misrouted | eval index="netfw"],
  [search index=netauth earliest=-7d
   | where looks_like_traffic=1 OR looks_like_process=1 OR looks_like_netops=1
   | stats count as misrouted | eval index="netauth"],
  [search index=osnix earliest=-7d
   | where looks_like_fw_traffic=1 OR looks_like_ad_auth=1 OR looks_like_netops=1
   | stats count as misrouted | eval index="osnix"],
  [search index=netops earliest=-7d
   | where looks_like_fw_traffic=1 OR looks_like_auth=1 OR looks_like_process=1
   | stats count as misrouted | eval index="netops"]
| append [
  search index=netfw OR index=netauth OR index=osnix OR index=netops earliest=-7d
  | stats count as total by index
]
| stats first(misrouted) as misrouted_count, first(total) as total_count by index
| eval misrouted_pct=round(misrouted_count/total_count*100, 2)
| eval status=if(misrouted_pct > 2, "ALERT", if(misrouted_pct > 1, "WARNING", "OK"))
| table index, total_count, misrouted_count, misrouted_pct, status
| sort - misrouted_count
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Top Misrouting Sources</title>
      <chart>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d
   | where looks_like_auth=1 OR looks_like_process=1 OR looks_like_netops=1
   | stats count by source, sourcetype
   | eval current_index="netfw"],
  [search index=netauth earliest=-7d
   | where looks_like_traffic=1 OR looks_like_process=1 OR looks_like_netops=1
   | stats count by source, sourcetype
   | eval current_index="netauth"]
| stats sum(count) as misrouted_events by source, sourcetype, current_index
| sort - misrouted_events
| head 20
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
      </chart>
    </panel>
  </row>

  <row>
    <panel>
      <title>Misrouting Trend (7 Days)</title>
      <chart>
        <search>
          <query>
index=netfw OR index=netauth OR index=osnix OR index=netops earliest=-7d
| eval misrouted=case(
    index="netfw" AND (looks_like_auth=1 OR looks_like_process=1), 1,
    index="netauth" AND (looks_like_traffic=1 OR looks_like_process=1), 1,
    1, 0
  )
| timechart sum(misrouted) as misrouted_count by index
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
      </chart>
    </panel>
  </row>
</dashboard>
```

## Step 5: Create Remediation Playbook (45 minutes)

Document how to fix misrouting:

```markdown
# Misrouting Remediation Playbook

## When You Find Misrouted Events

### Step 1: Confirm the Issue
1. Verify events are truly in wrong index
2. Check if this is expected (sometimes justified)
3. Quantify impact (volume, time duration)

### Step 2: Identify Root Cause
- Is it a source configuration issue?
- Is it a parsing/extraction issue?
- Is it a collection/forwarding issue?

### Step 3: Classify by Severity

**CRITICAL** (fix within 24 hours):
- > 5% of index is misrouted
- Affects security-relevant events
- Breaks compliance requirements

**HIGH** (fix within 1 week):
- 2-5% of index is misrouted
- Affects operational analysis
- Growing trend

**MEDIUM** (fix within 2 weeks):
- 0.5-2% of index is misrouted
- Minimal impact
- Isolated to single source

**LOW** (fix within 1 month):
- < 0.5% of index is misrouted
- Minimal impact, low volume

### Step 4: Fix Options

#### Option A: Fix at Source
Best practice - fix the source configuration

Example: VPN concentrator sends authentication logs to wrong index
```
1. SSH to VPN device
2. Locate syslog configuration
3. Update destination to send auth logs to netauth index
4. Test with sample events
5. Monitor for 24 hours
6. Document change
```

#### Option B: Add Routing Rule
Use Splunk's props.conf to route events

```
# In props.conf on heavy forwarder or indexer
[source::vpn_concentrator]
TRANSFORMS = route_auth_to_netauth

# In transforms.conf
[route_auth_to_netauth]
REGEX = (authentication|auth|login)
DEST_KEY = _MetaData:Index
FORMAT = netauth
```

#### Option C: Manual Remediation (Temporary)
If source can't be fixed quickly:

1. Create saved search to identify misrouted
2. Export misrouted events
3. Tag them appropriately
4. Document workaround
5. Schedule fix in next maintenance window

### Step 5: Verify Fix
```spl
# After fix, verify no more misrouting from that source
index=netfw source=vpn_concentrator earliest=-24h
| where looks_like_auth=1
| stats count
```

Should return 0 or near-0 count.

### Step 6: Monitor
- Add to quality dashboard
- Set alerts for regression
- Review monthly
```

## Step 6: Set Up Alerting (30 minutes)

Create alerts for misrouting spikes:

```spl
# Alert: Misrouting increased above threshold
index=netfw OR index=netauth OR index=osnix OR index=netops earliest=-1d
| eval misrouted=case(
    index="netfw" AND (looks_like_auth=1 OR looks_like_process=1), 1,
    index="netauth" AND (looks_like_traffic=1), 1,
    1, 0
  )
| stats count as total_events, sum(misrouted) as misrouted_count by index
| eval misrouted_pct=round(misrouted_count/total_events*100, 2)
| where misrouted_pct > 2
| eval alert_message="ALERT: " + index + " has " + misrouted_pct + "% misrouted events (threshold: 2%)"
```

## Deliverables Checklist

By end of Phase 4b (Misrouted Detection), you should have:

- [ ] Index signature definitions documented
- [ ] Misrouting detection queries for all 4 indexes
- [ ] Quantification of current misrouting %
- [ ] Root cause analysis completed
- [ ] Misrouting dashboard created
- [ ] Remediation playbook documented
- [ ] Alerts configured
- [ ] Remediation plan with timelines

## Next Steps

Once you complete misrouted detection:
1. ✅ You can find and fix data in wrong indexes
2. ⏭️ Move to Phase 4c: [08-malformed-events.md](08-malformed-events.md)
3. In Phase 4c: Detect malformed data

---

**Tip**: Misrouting often points to collection/forwarding issues. Fix at the source when possible, not with workarounds.
