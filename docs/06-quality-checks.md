# Phase 4a: Data Quality Framework

**Phase**: 4 of 4 (Part 1)
**Duration**: Weeks 7-8
**Time Commitment**: 8-10 hours
**Skill Level**: Intermediate

## Goal

Create a framework for detecting, tracking, and remediating data quality issues. You'll build automated checks that answer:
- How complete is our data? (% of required fields present)
- How correct is our data? (% in valid formats)
- How consistent is our data? (field naming, data types)
- How fresh is our data? (delays in ingestion)
- How unique is our data? (duplicates?)
- Is data routed correctly? (right index?)

## Why This Matters

Poor data quality destroys analysis. Example impacts:
- Missing fields → incomplete investigations
- Wrong data format → automation fails
- Wrong index → data not found
- Duplicates → inflated counts
- Stale data → missing active threats

This phase makes quality visible and actionable.

## Quality Dimensions

### 1. Completeness
Do events have required fields?

```spl
index=netfw
| stats count, count(eval(isnotnull(src_ip))) as has_src_ip,
          count(eval(isnotnull(dest_ip))) as has_dest_ip,
          count(eval(isnotnull(action))) as has_action
| eval src_ip_completeness=round(has_src_ip/count*100, 2),
       dest_ip_completeness=round(has_dest_ip/count*100, 2),
       action_completeness=round(has_action/count*100, 2)
```

### 2. Correctness
Are field values in valid formats?

```spl
index=netfw
| stats count,
  count(eval(match(src_ip, "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"))) as valid_src_ips,
  count(eval(match(dest_ip, "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"))) as valid_dest_ips
| eval src_ip_validity=round(valid_src_ips/count*100, 2),
       dest_ip_validity=round(valid_dest_ips/count*100, 2)
```

### 3. Consistency
Do fields across sources have same meaning and format?

```spl
(index=netfw OR index=netops OR index=netauth OR index=osnix)
| fieldsummary
| search field=src_ip
| stats count by index
```

### 4. Timeliness
Is data arriving with acceptable delay?

```spl
index=netfw
| stats max(_time) as latest
| eval delay_minutes=round((now()-latest)/60),
       status=if(delay_minutes < 5, "Good",
                 if(delay_minutes < 15, "Warning", "Critical"))
```

### 5. Uniqueness
Are there duplicate events?

```spl
index=netfw
| dedup src_ip, dest_ip, dest_port, action
| stats count as unique_count
| append [search index=netfw | stats count as total_count]
| stats first(unique_count) as unique, first(total_count) as total
| eval duplicate_pct=round((total-unique)/total*100, 2)
```

### 6. Validity
Is data in correct index? (misrouted detection)

```spl
index=netfw
| eval looks_like_auth_event=if(
  match(_raw, "login|password|authentication|auth|user.*success|user.*failure"),
  1, 0)
| where looks_like_auth_event=1
| stats count
```

## Step 1: Define Quality Thresholds (45 minutes)

For each quality check, define what's acceptable:

Create file: `templates/quality-thresholds.yaml`

```yaml
quality_framework:
  version: "1.0"
  created: "2025-10-31"

  completeness:
    netfw:
      src_ip: 99%
      dest_ip: 99%
      action: 99%
      timestamp: 100%
    netauth:
      user: 99%
      status: 99%
      src_ip: 85%  # Some auth doesn't have source IP
      timestamp: 100%
    osnix:
      host: 100%
      timestamp: 100%
      severity: 80%  # Not all events have severity
    netops:
      host: 100%
      timestamp: 100%
      severity: 70%  # Performance metrics may lack severity

  correctness:
    netfw:
      src_ip_format: "IP"  # Must match IP regex
      dest_ip_format: "IP"
      action_enum: ["allow", "deny", "drop"]  # Only these values
      port_range: "0-65535"
    netauth:
      user_format: "string"
      status_enum: ["success", "failure", "unknown"]
    osnix:
      host_format: "hostname"
      exit_code_range: "-1-65535"

  consistency:
    # Same concept should have same name across indexes
    source_ip_field_names: ["src_ip", "source_ip"]  # These should map to standard "src_ip"
    destination_ip_field_names: ["dest_ip", "destination_ip"]
    alert_threshold: 5  # Alert if more than 5 names for same concept

  timeliness:
    netfw:
      max_delay_minutes: 5
      expected_volume: 2500000  # per day
      volume_variance: 0.20  # Allow 20% variance
    netauth:
      max_delay_minutes: 2
      expected_volume: 1000000
      volume_variance: 0.15
    osnix:
      max_delay_minutes: 3
      expected_volume: 3500000
      volume_variance: 0.25  # Higher variance OK for this index
    netops:
      max_delay_minutes: 5
      expected_volume: 500000
      volume_variance: 0.30

  uniqueness:
    # Duplicate rate acceptable threshold
    netfw: 1%  # Accept 1% duplicates max
    netauth: 0.1%  # Authentication stricter
    osnix: 2%
    netops: 1%

  misrouting:
    # % of events detected in wrong index
    alert_threshold_pct: 2  # Alert if 2%+ of index looks misrouted
    expected_misrouting: 0.1%  # We expect some noise

  overall_quality_score:
    excellent: 95-100%
    good: 85-95%
    acceptable: 70-85%
    poor: 50-70%
    critical: <50%
```

## Step 2: Build Quality Check Queries (120 minutes)

Create individual queries for each check. Save in `queries/quality-checks/`

### Completeness Checks

**netfw_completeness.spl**:
```spl
index=netfw
| stats count,
  count(eval(isnotnull(src_ip))) as has_src_ip,
  count(eval(isnotnull(dest_ip))) as has_dest_ip,
  count(eval(isnotnull(action))) as has_action,
  count(eval(isnotnull(timestamp) OR isnotnull(_time))) as has_timestamp
| eval src_ip_pct=round(has_src_ip/count*100, 2),
       dest_ip_pct=round(has_dest_ip/count*100, 2),
       action_pct=round(has_action/count*100, 2),
       timestamp_pct=round(has_timestamp/count*100, 2)
| table src_ip_pct, dest_ip_pct, action_pct, timestamp_pct
```

**netauth_completeness.spl**:
```spl
index=netauth
| stats count,
  count(eval(isnotnull(user))) as has_user,
  count(eval(isnotnull(status))) as has_status,
  count(eval(isnotnull(src_ip))) as has_src_ip,
  count(eval(isnotnull(_time))) as has_timestamp
| eval user_pct=round(has_user/count*100, 2),
       status_pct=round(has_status/count*100, 2),
       src_ip_pct=round(has_src_ip/count*100, 2),
       timestamp_pct=round(has_timestamp/count*100, 2)
| table user_pct, status_pct, src_ip_pct, timestamp_pct
```

### Correctness Checks

**netfw_ip_validation.spl**:
```spl
index=netfw
| stats count,
  count(eval(match(src_ip, "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"))) as valid_src,
  count(eval(match(dest_ip, "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"))) as valid_dest
| eval src_validity=round(valid_src/count*100, 2),
       dest_validity=round(valid_dest/count*100, 2)
| eval src_status=if(src_validity >= 99, "PASS", "FAIL"),
       dest_status=if(dest_validity >= 99, "PASS", "FAIL")
| table src_validity, dest_validity, src_status, dest_status
```

**netfw_action_validation.spl**:
```spl
index=netfw
| stats count as total,
  count(eval(action IN ("allow", "deny", "drop"))) as valid_actions
| eval invalid_count=total-valid_actions,
       invalid_pct=round(invalid_count/total*100, 2)
| where invalid_count > 0
| fields action, invalid_count, invalid_pct
```

**netfw_port_validation.spl**:
```spl
index=netfw
| eval port_numeric=tonumber(dest_port)
| stats count(eval(isnotnull(port_numeric) AND port_numeric >= 0 AND port_numeric <= 65535)) as valid_ports,
  count as total
| eval port_validity=round(valid_ports/total*100, 2)
```

### Consistency Checks

**field_naming_consistency.spl**:
```spl
(index=netfw OR index=netops OR index=netauth OR index=osnix)
| fieldsummary
| search field=src_ip OR field=source_ip OR field=source OR field=srcip
| stats count as field_count by field, index
| eventstats sum(field_count) as total_for_field by field
| eval unique_names_for_concept=count(field)
| table field, index, field_count, unique_names_for_field
```

### Timeliness Checks

**data_freshness.spl**:
```spl
index=netfw
| stats max(_time) as latest_time
| eval current_time=now(),
       delay_seconds=current_time-latest_time,
       delay_minutes=round(delay_seconds/60),
       status=case(
         delay_minutes < 5, "Good",
         delay_minutes < 15, "Warning",
         1, "Critical"
       )
| table latest_time, delay_minutes, status
```

**volume_anomaly.spl**:
```spl
index=netfw
| timechart count as daily_count span=1d
| stats avg(daily_count) as avg_volume,
        stdev(daily_count) as std_dev,
        max(daily_count) as max_volume,
        min(daily_count) as min_volume
| eval normal_range_low=round(avg_volume - (std_dev*2)),
       normal_range_high=round(avg_volume + (std_dev*2))
| table avg_volume, normal_range_low, normal_range_high
```

### Uniqueness Checks

**duplicate_detection.spl**:
```spl
index=netfw
| dedup src_ip, dest_ip, dest_port, action, _time
| stats count as unique_events
| append [search index=netfw | stats count as total_events]
| stats first(unique_events) as unique, first(total_events) as total
| eval duplicate_count=total-unique,
       duplicate_pct=round(duplicate_count/total*100, 2)
| where duplicate_count > 0
| table duplicate_count, duplicate_pct, total, unique
```

## Step 3: Create Quality Scoring Formula (30 minutes)

Define how to calculate overall quality score:

```spl
# Quality Score Calculation

| eval quality_components=0

# Completeness (30% weight)
| eval completeness=(src_ip_pct + dest_ip_pct + action_pct + timestamp_pct)/4
| eval completeness_score=completeness*0.30

# Correctness (30% weight)
| eval correctness=(src_validity + dest_validity + action_validity + port_validity)/4
| eval correctness_score=correctness*0.30

# Consistency (15% weight)
| eval consistency_score=(100-field_name_variations_pct)*0.15

# Timeliness (15% weight)
| eval timeliness_status=case(
    delay_minutes < 5, 100,
    delay_minutes < 15, 70,
    delay_minutes < 30, 40,
    1, 0)
| eval timeliness_score=timeliness_status*0.15

# Uniqueness (10% weight)
| eval uniqueness_score=(100-duplicate_pct)*0.10

# Overall Score
| eval overall_quality_score=round(
  completeness_score +
  correctness_score +
  consistency_score +
  timeliness_score +
  uniqueness_score, 2)

| eval quality_grade=case(
    overall_quality_score >= 95, "A (Excellent)",
    overall_quality_score >= 85, "B (Good)",
    overall_quality_score >= 70, "C (Acceptable)",
    overall_quality_score >= 50, "D (Poor)",
    1, "F (Critical)")
```

## Step 4: Build Quality Dashboard (90 minutes)

Create file: Splunk dashboard XML

```xml
<dashboard version="1.1">
  <label>Data Quality Scorecard</label>
  <description>Quality metrics for all four indexes</description>

  <row>
    <panel>
      <title>Overall Quality Score by Index</title>
      <gauge>
        <search>
          <query>
            index=netfw earliest=-7d
            | stats count,
              count(eval(isnotnull(src_ip))) as has_src,
              count(eval(match(src_ip, "^\d{1,3}"))) as valid_src
            | eval completeness=round(has_src/count*100),
                   correctness=round(valid_src/count*100),
                   overall=round((completeness+correctness)/2)
            | fields overall
          </query>
          <earliest>-7d@d</earliest>
          <latest>now</latest>
          <refresh>1h</refresh>
        </search>
        <option name="gauge.minimumNumber">0</option>
        <option name="gauge.maximumNumber">100</option>
        <option name="gauge.state.ranges">["0","50","70","85","95"]</option>
        <option name="gauge.state.colors">["0xDC4E41","0xF58F39","0xF7BC38","0x53A051","0x006D76"]</option>
      </gauge>
    </panel>

    <panel>
      <title>netauth Quality</title>
      <gauge>
        <search>
          <query>
            index=netauth earliest=-7d
            | stats count,
              count(eval(isnotnull(user) AND isnotnull(status))) as complete
            | eval score=round(complete/count*100)
            | fields score
          </query>
        </search>
        <option name="gauge.minimumNumber">0</option>
        <option name="gauge.maximumNumber">100</option>
      </gauge>
    </panel>
  </row>

  <row>
    <panel>
      <title>Completeness by Field</title>
      <table>
        <search>
          <query>
| loadjob savedsearch="quality_completeness_check"
| table field, completeness_pct, status
| sort - completeness_pct
          </query>
          <earliest>-7d@d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Data Freshness</title>
      <chart>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops)
| timechart max(_time) by index
| eval netfw_delay=round((now()-netfw)/60),
       netauth_delay=round((now()-netauth)/60),
       osnix_delay=round((now()-osnix)/60),
       netops_delay=round((now()-netops)/60)
          </query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
      </chart>
    </panel>
  </row>

  <row>
    <panel>
      <title>Duplicate Events Detection</title>
      <table>
        <search>
          <query>
            | union
            [search index=netfw | dedup src_ip, dest_ip, dest_port | stats count as unique | eval index="netfw"],
            [search index=netauth | dedup user, status | stats count as unique | eval index="netauth"],
            [search index=osnix | dedup host, process_name | stats count as unique | eval index="osnix"],
            [search index=netops | dedup host | stats count as unique | eval index="netops"]
            | append [
              search index=netfw | stats count as total | eval index="netfw"
            ]
            | stats first(unique) as unique_count, first(total) as total_count by index
            | eval duplicate_count=total_count-unique_count,
                   duplicate_pct=round(duplicate_count/total_count*100, 2)
            | table index, total_count, unique_count, duplicate_count, duplicate_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Step 5: Create Quality Issues Report (60 minutes)

Build a report of quality issues found:

```spl
index=netfw
| where src_ip_completeness < 99 OR action_validity < 99
| eval issue_type=case(
    src_ip_completeness < 99, "Missing src_ip",
    action_validity < 99, "Invalid action value",
    1, "Other"
  )
| stats count by issue_type, source, sourcetype
| sort - count
```

Document findings:

```markdown
# Data Quality Issues Report
Date: October 31, 2025
Period: Last 7 days

## Critical Issues (Fix immediately)
- [ ] netauth: 2% of events missing required 'status' field
  - Affected source: RADIUS server
  - Impact: Cannot classify login success/failure
  - Remediation: Fix RADIUS field extraction

- [ ] netfw: 500 events with invalid IP format in src_ip
  - Affected source: Palo Alto 5
  - Impact: Cannot route these events for analysis
  - Remediation: Update Palo Alto extraction rules

## Warnings (Fix this week)
- [ ] osnix: 15% of events missing hostname field
  - Affected source: syslog from unidentified sources
  - Impact: Cannot identify source host
  - Remediation: Add hostname field extraction

## Observations (Monitor)
- [ ] netops: 0.5% duplicate events
  - Cause: Normal load balancer duplicates
  - Action: Monitor, investigate if > 2%
```

## Step 6: Create Alerting (45 minutes)

Set up alerts for quality breaches:

```spl
# Alert: Quality Score Below Threshold
(index=netfw OR index=netauth OR index=osnix OR index=netops)
| ... [quality score calculation] ...
| where overall_quality_score < 85
| eval message="Quality degradation in " + index + ": " + overall_quality_score + "%"
| alert
```

**Alert Actions**:
- Email to data team
- Slack notification
- Create ticket in tracking system
- Add to incident response dashboard

## Deliverables Checklist

By end of Phase 4a (Quality Framework), you should have:

- [ ] Quality thresholds defined in YAML
- [ ] Completeness check queries for all indexes
- [ ] Correctness validation queries
- [ ] Consistency check queries
- [ ] Timeliness monitoring queries
- [ ] Uniqueness/deduplication detection
- [ ] Overall quality scoring formula
- [ ] Quality scorecard dashboard
- [ ] Issues report with remediation steps
- [ ] Alerts configured

## Next Steps

Once you complete quality framework:
1. ✅ You can see how healthy your data is
2. ⏭️ Move to Phase 4b: [07-misrouted-detection.md](07-misrouted-detection.md)
3. In Phase 4b: Find data in wrong indexes

---

**Tip**: Run quality checks daily. Set a weekly meeting to review issues and track remediation.
