# Phase 4c: Detecting Malformed & Incomplete Events

**Phase**: 4 of 4 (Part 3)
**Duration**: Weeks 7-8 (concurrent with 4a & 4b)
**Time Commitment**: 3-4 hours
**Skill Level**: Intermediate

## Goal

Find events that are:
- **Incomplete**: Missing critical fields
- **Malformed**: Unparseable or incorrect structure
- **Corrupt**: Truncated, encoding issues, invalid characters
- **Invalid**: Data in wrong format for field type

Examples:
- IP address in wrong format (not matching regex)
- Missing user field in authentication event
- Truncated event (incomplete message)
- Character encoding issues (mojibake)

## Why This Matters

Malformed data breaks analysis:
- ❌ Can't extract required fields
- ❌ Automated analysis fails
- ❌ Inflates error counts
- ❌ Looks like security events when it's just garbage
- ❌ Wastes time on false positives

This phase identifies and quantifies malformed events.

## Types of Malformation

### 1. Field Missing Entirely
Event doesn't have a required field

```
Expected: user=jsmith status=success
Actual: status=success (no user field)
```

### 2. Field Present but Empty
Field extracted but has no value

```
Expected: user=jsmith
Actual: user= (empty)
```

### 3. Wrong Data Type
Field has value but wrong format

```
Expected: port=443 (numeric)
Actual: port=4a3 (invalid - contains letter)
```

### 4. Value Out of Range
Field value doesn't make sense

```
Expected: exit_code=0-255 (Unix exit codes)
Actual: exit_code=99999 (impossible)
```

### 5. Invalid Format
Field value doesn't match expected pattern

```
Expected: src_ip=192.168.1.1 (four octets)
Actual: src_ip=192.168.1 (only three)
```

### 6. Encoding Issues
Characters corrupted or unreadable

```
Expected: user=jsmith
Actual: user=j\xff\xfe smith (mojibake)
```

### 7. Truncated Event
Message cut off mid-sentence

```
Expected: error_message="Unable to connect to database server"
Actual: error_message="Unable to connect to datab" (truncated)
```

### 8. Duplicate/Conflicting Fields
Same field appears with different values

```
Expected: user=jsmith
Actual: user=jsmith AND user=admin (conflict)
```

## Step 1: Catalog Expected Field Formats (60 minutes)

For each critical field, define valid formats:

Create file: `templates/field-validation-rules.yaml`

```yaml
validation_rules:
  version: "1.0"

  netfw:
    src_ip:
      type: "IPv4"
      pattern: "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"
      valid_ranges: ["1-255", "1-255", "1-255", "1-255"]
      required: true
      malformed_threshold: 1%

    dest_ip:
      type: "IPv4"
      pattern: "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"
      required: true
      malformed_threshold: 1%

    dest_port:
      type: "integer"
      range: [0, 65535]
      required: false
      malformed_threshold: 5%

    action:
      type: "enumerated"
      valid_values: ["allow", "deny", "drop", "reject"]
      required: true
      malformed_threshold: 0.5%

    protocol:
      type: "enumerated"
      valid_values: ["tcp", "udp", "icmp", "esp", "ah"]
      required: false
      malformed_threshold: 2%

    bytes_in:
      type: "integer"
      range: [0, null]  # null = no upper limit
      required: false
      malformed_threshold: 5%

  netauth:
    user:
      type: "string"
      pattern: "^[a-zA-Z0-9._-]+$"  # Typical AD usernames
      min_length: 1
      max_length: 256
      required: true
      malformed_threshold: 0.5%

    status:
      type: "enumerated"
      valid_values: ["success", "failure", "unknown"]
      required: true
      malformed_threshold: 1%

    src_ip:
      type: "IPv4"
      pattern: "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"
      required: false  # Some auth doesn't have source IP
      malformed_threshold: 5%

  osnix:
    host:
      type: "string"
      pattern: "^[a-zA-Z0-9.-]+$"
      required: true
      malformed_threshold: 0.5%

    process_name:
      type: "string"
      pattern: "^[a-zA-Z0-9._-/]+$"
      required: false
      malformed_threshold: 2%

    user:
      type: "string"
      pattern: "^[a-zA-Z0-9._-]+$|^root$"
      required: false
      malformed_threshold: 1%

    exit_code:
      type: "integer"
      range: [-1, 255]  # -1 means still running
      required: false
      malformed_threshold: 2%

  netops:
    host:
      type: "string"
      pattern: "^[a-zA-Z0-9.-]+$"
      required: true
      malformed_threshold: 0.5%

    severity:
      type: "enumerated"
      valid_values: ["critical", "high", "medium", "low", "info"]
      required: false
      malformed_threshold: 2%

    metric_value:
      type: "numeric"
      range: [0, null]
      required: false
      malformed_threshold: 5%
```

## Step 2: Create Field Validation Queries (120 minutes)

For each index and critical field, create validation queries:

### netfw Validation Queries

**netfw_src_ip_validation.spl**:
```spl
index=netfw
| stats count as total,
  count(eval(isnotnull(src_ip))) as has_field,
  count(eval(match(src_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"))) as valid_format,
  count(eval(match(src_ip, "^(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})$") AND
    tonumber(src_ip_match_1) <= 255 AND
    tonumber(src_ip_match_2) <= 255 AND
    tonumber(src_ip_match_3) <= 255 AND
    tonumber(src_ip_match_4) <= 255)) as valid_range
| eval missing_pct=round((total-has_field)/total*100, 2),
       invalid_format_pct=round((has_field-valid_format)/total*100, 2),
       out_of_range_pct=round((valid_format-valid_range)/total*100, 2),
       overall_valid_pct=round(valid_range/total*100, 2)
| eval status=case(
    overall_valid_pct >= 99, "PASS",
    overall_valid_pct >= 95, "WARNING",
    1, "FAIL"
  )
| table total, has_field, missing_pct, invalid_format_pct, out_of_range_pct, overall_valid_pct, status
```

**netfw_action_validation.spl**:
```spl
index=netfw
| stats count as total,
  count(eval(isnotnull(action))) as has_field,
  count(eval(action IN ("allow", "deny", "drop", "reject"))) as valid_value
| eval missing_pct=round((total-has_field)/total*100, 2),
       invalid_value_pct=round((has_field-valid_value)/has_field*100, 2),
       overall_valid_pct=round(valid_value/total*100, 2)
| eval status=case(
    overall_valid_pct >= 99.5, "PASS",
    overall_valid_pct >= 98, "WARNING",
    1, "FAIL"
  )
| table total, has_field, valid_value, missing_pct, invalid_value_pct, overall_valid_pct, status
```

### netauth Validation Queries

**netauth_user_validation.spl**:
```spl
index=netauth
| stats count as total,
  count(eval(isnotnull(user))) as has_field,
  count(eval(len(user) > 0)) as not_empty,
  count(eval(match(user, "^[a-zA-Z0-9._-]+$"))) as valid_format
| eval missing_pct=round((total-has_field)/total*100, 2),
       empty_pct=round((has_field-not_empty)/total*100, 2),
       invalid_format_pct=round((not_empty-valid_format)/total*100, 2),
       overall_valid_pct=round(valid_format/total*100, 2)
| eval status=case(
    overall_valid_pct >= 99, "PASS",
    overall_valid_pct >= 95, "WARNING",
    1, "FAIL"
  )
| table total, missing_pct, empty_pct, invalid_format_pct, overall_valid_pct, status
```

### osnix Validation Queries

**osnix_exit_code_validation.spl**:
```spl
index=osnix isnotnull(exit_code)
| eval exit_code_numeric=tonumber(exit_code)
| stats count as total,
  count(eval(isnotnull(exit_code_numeric))) as parseable,
  count(eval(exit_code_numeric >= -1 AND exit_code_numeric <= 255)) as in_range
| eval unparseable_pct=round((total-parseable)/total*100, 2),
       out_of_range_pct=round((parseable-in_range)/total*100, 2),
       overall_valid_pct=round(in_range/total*100, 2)
| eval status=case(
    overall_valid_pct >= 98, "PASS",
    overall_valid_pct >= 90, "WARNING",
    1, "FAIL"
  )
| table total, parseable, in_range, unparseable_pct, out_of_range_pct, overall_valid_pct, status
```

## Step 3: Identify Malformed Events (60 minutes)

Create queries to find specific malformed events:

**Find events with missing critical fields**:
```spl
index=netfw
| where isnotnull(src_ip) AND isnotnull(dest_ip) AND isnotnull(action)
| stats count as complete_events
| append [
  search index=netfw
  | where isnull(src_ip) OR isnull(dest_ip) OR isnull(action)
  | stats count as incomplete_events
]
| stats first(complete_events) as complete, first(incomplete_events) as incomplete
| eval incomplete_pct=round(incomplete/(complete+incomplete)*100, 2)
| where incomplete > 0
```

**Find events with invalid field formats**:
```spl
index=netfw
| where NOT match(src_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$")
| stats count by source, sourcetype, src_ip
| eval reason="Invalid src_ip format: " + src_ip
| sort - count
| head 20
```

**Find truncated events**:
```spl
index=netfw
| where len(_raw) > 4000 OR len(message) > 10000
| stats count by source
| eval reason="Events may be truncated (unusually long)"
```

**Find encoding issues**:
```spl
index=netfw _raw=*\x00* OR _raw=*\xff*
| stats count by source, sourcetype
| eval reason="Possible encoding issues (null bytes or high bytes)"
```

## Step 4: Create Malformation Severity Levels (30 minutes)

Not all malformations are equal:

```markdown
# Malformation Severity

## CRITICAL (Fix immediately)
- Missing critical field in > 1% of events
  - Example: 50K events in netfw missing src_ip
  - Impact: Can't route these events for analysis
  - Action: Fix source configuration, re-parse

- Invalid format in > 2% of events
  - Example: 50K invalid IP formats
  - Impact: Automation fails, false alerts
  - Action: Fix extraction rules

- Encoding corruption > 0.5%
  - Example: Mojibake in 15K events
  - Impact: Unreadable, can't parse
  - Action: Fix syslog encoding, use UTF-8

## HIGH (Fix this week)
- Missing optional fields in > 5% of events
  - Example: 25K events missing port numbers
  - Impact: Limited analysis capability
  - Action: Fix extraction if data is present

- Out-of-range values in > 2% of events
  - Example: Exit codes > 255
  - Impact: May indicate data corruption
  - Action: Investigate source

## MEDIUM (Fix this month)
- Minor formatting issues < 2%
- Inconsistent field naming (addressed in Phase 2)

## LOW (Monitor)
- Rare edge cases < 0.5%
- Non-critical fields empty occasionally
```

## Step 5: Create Malformation Dashboard (90 minutes)

Build a dashboard to visualize malformed events:

```xml
<dashboard>
  <label>Malformed Events Detection</label>
  <description>Find and track data quality issues</description>

  <row>
    <panel>
      <title>Field Completeness Summary</title>
      <table>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d
   | stats count as total,
     count(eval(isnotnull(src_ip) AND isnotnull(dest_ip) AND isnotnull(action))) as complete
   | eval index="netfw"],
  [search index=netauth earliest=-7d
   | stats count as total,
     count(eval(isnotnull(user) AND isnotnull(status))) as complete
   | eval index="netauth"],
  [search index=osnix earliest=-7d
   | stats count as total,
     count(eval(isnotnull(host))) as complete
   | eval index="osnix"],
  [search index=netops earliest=-7d
   | stats count as total,
     count(eval(isnotnull(host))) as complete
   | eval index="netops"]
| eval incomplete=total-complete,
       incomplete_pct=round(incomplete/total*100, 2),
       status=if(incomplete_pct > 5, "ALERT", if(incomplete_pct > 1, "WARNING", "OK"))
| table index, total, complete, incomplete, incomplete_pct, status
| sort - incomplete
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>netfw Field Validity</title>
      <chart>
        <search>
          <query>
index=netfw earliest=-7d
| eval src_ip_valid=if(match(src_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"), 1, 0),
       dest_ip_valid=if(match(dest_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"), 1, 0),
       action_valid=if(action IN ("allow", "deny", "drop"), 1, 0),
       port_valid=if(isnull(dest_port) OR tonumber(dest_port) >= 0 AND tonumber(dest_port) <= 65535, 1, 0)
| stats count as total,
  sum(src_ip_valid) as src_ip_valid,
  sum(dest_ip_valid) as dest_ip_valid,
  sum(action_valid) as action_valid,
  sum(port_valid) as port_valid
| eval src_ip_pct=round(src_ip_valid/total*100),
       dest_ip_pct=round(dest_ip_valid/total*100),
       action_pct=round(action_valid/total*100),
       port_pct=round(port_valid/total*100)
| fields src_ip_pct, dest_ip_pct, action_pct, port_pct
| chart src_ip_pct, dest_ip_pct, action_pct, port_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
      </chart>
    </panel>

    <panel>
      <title>netauth User Field Validity</title>
      <gauge>
        <search>
          <query>
index=netauth earliest=-7d
| stats count as total,
  count(eval(isnotnull(user) AND len(user) > 0 AND match(user, "^[a-zA-Z0-9._-]+$"))) as valid
| eval valid_pct=round(valid/total*100)
| fields valid_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="gauge.minimumNumber">0</option>
        <option name="gauge.maximumNumber">100</option>
        <option name="gauge.state.ranges">["0","50","80","95","100"]</option>
      </gauge>
    </panel>
  </row>

  <row>
    <panel>
      <title>Truncated/Encoding Issues</title>
      <table>
        <search>
          <query>
| union
  [search index=netfw _raw=*\x00* OR _raw=*\xff* earliest=-7d
   | stats count as issues | eval issue_type="Encoding problems"],
  [search index=netfw len(_raw) > 8000 earliest=-7d
   | stats count as issues | eval issue_type="Truncated events"]
| where issues > 0
| table issue_type, issues
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Malformed Events Trend</title>
      <chart>
        <search>
          <query>
index=netfw earliest=-30d
| eval is_malformed=case(
    isnull(src_ip) OR isnull(dest_ip) OR isnull(action), 1,
    NOT match(src_ip, "^\\d{1,3}"), 1,
    NOT match(dest_ip, "^\\d{1,3}"), 1,
    NOT action IN ("allow", "deny", "drop"), 1,
    1, 0
  )
| timechart count(eval(is_malformed=1)) as malformed_count, count as total_count
| eval malformed_pct=round(malformed_count/total_count*100, 2)
          </query>
          <earliest>-30d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
      </chart>
    </panel>
  </row>
</dashboard>
```

## Step 6: Create Remediation Procedures (45 minutes)

Document how to fix each type of malformation:

```markdown
# Malformation Remediation Procedures

## Missing Required Field

### Investigation
1. Identify which field is missing
2. Quantify impact (% of events, which sources)
3. Determine if source really has this data

```spl
# Find missing field
index=netfw
| where isnull(src_ip)
| stats count by source, sourcetype
```

### Fixes (in order of preference)

**1. Fix at Source** (best)
- Contact source owner
- Verify they can provide the field
- Update their logging configuration
- Test in non-production first

**2. Extract from Raw Data** (if data is present)
- Field data exists in _raw but not extracted
- Add extraction rule in props.conf/transforms.conf
- Test extraction with sample data
- Document the regex pattern

**3. Use Default/Placeholder** (temporary)
```
In transforms.conf:
[add_missing_src_ip]
REGEX = (.*)
FORMAT = src_ip::unknown
```

**4. Filter Out** (if truly not applicable)
- Document that some events legitimately lack field
- Adjust thresholds/alerts accordingly
- Don't try to force non-existent data

## Invalid Field Format

### Investigation
```spl
# Find invalid src_ip
index=netfw
| where NOT match(src_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$")
| stats count by src_ip
| sort - count
| head 20
```

### Fixes

**1. Update Extraction Rule**
- Extraction regex is capturing wrong data
- Refine the regex pattern
- Use named groups: `(?<src_ip>\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3})`

**2. Fix Source Data**
- Source is generating malformed data
- Ask source team to fix their output format
- Verify with test data

**3. Normalize in Splunk**
```spl
| eval src_ip_clean=if(match(src_ip, "^\\d{1,3}\\."), src_ip, "INVALID")
| rename src_ip_clean as src_ip
```

## Encoding Issues

### Investigation
```spl
index=netfw _raw=*\x00* OR _raw=*\xff*
| stats count by source
```

### Fixes

**1. Fix Encoding at Source** (best)
- Tell source to use UTF-8 or ASCII
- Stop using multi-byte encodings
- Verify fix with sample logs

**2. Configure Heavy Forwarder**
```
In props.conf on heavy forwarder:
[source::problem_source]
CHARSET = utf-8
TRUNCATE = 10000
```

**3. Use iconv in Splunk** (heavy forwarder only)
```
| eval _raw=iconv(_raw, "utf-16", "utf-8")
```

## Truncated Events

### Investigation
```spl
index=netfw len(_raw) > 8000
| stats count by source, sourcetype
```

### Fixes

**1. Increase Max Message Length**
- In props.conf:
```
[source::verbose_source]
MAX_EXTRACT_LEN = 10000  # or higher
```

**2. Fix Source to be Less Verbose**
- Don't log everything
- Summarize information
- Filter at source

**3. Compress Information**
- Move to structured logging (JSON, XML)
- Use shorter field names
- Avoid repetition

## Out-of-Range Values

### Investigation
```spl
index=osnix isnotnull(exit_code)
| where tonumber(exit_code) > 255 OR tonumber(exit_code) < -1
| stats count by source, exit_code
```

### Fixes

**1. Validate at Source**
- Source shouldn't generate impossible values
- Add validation on source side
- Return error to source if invalid

**2. Clamp/Normalize in Splunk**
```spl
| eval exit_code=case(
    exit_code > 255, 255,
    exit_code < -1, -1,
    1, exit_code
  )
```

**3. Investigate Root Cause**
- Why is source generating bad values?
- Is it a conversion issue?
- Is it a data type mismatch?
```

## Deliverables Checklist

By end of Phase 4c (Malformed Events), you should have:

- [ ] Field validation rules defined in YAML
- [ ] Validation queries for all critical fields
- [ ] Malformation detection queries created
- [ ] Severity levels defined for each issue type
- [ ] Malformed events dashboard created
- [ ] Remediation procedures documented
- [ ] Alerts set up for critical malformations
- [ ] Action items identified with owners & deadlines

## Next Steps

Once you complete malformed events detection:
1. ✅ You can detect and fix data quality issues
2. ⏭️ You have completed all 4 phases!
3. ⏭️ Next: [09-dashboard-setup.md](09-dashboard-setup.md) - Set up comprehensive monitoring

---

**Tip**: Fix malformations at the source when possible. Prevention is better than detection!
