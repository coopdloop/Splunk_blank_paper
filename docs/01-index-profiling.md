# Phase 1: Index Profiling & Discovery

**Phase**: 1 of 4
**Duration**: Weeks 1-2
**Time Commitment**: 8-10 hours
**Skill Level**: Beginner-Intermediate

## Goal

Understand what data you have in each of the four indexes by analyzing:
- Event count and volume trends
- Data sources and sourcetypes
- Field distribution and cardinality
- Data age and freshness
- High-level data characteristics

## Why This Matters

Before you can classify or model data, you need to know what you're working with. This phase answers:
- "How much data are we storing?"
- "Where does it come from?"
- "What fields do we have?"
- "Is it fresh?"

## Outputs of This Phase

At the end, you'll have:
1. ✅ Data volume report (events/day per index)
2. ✅ Source inventory (what sends data to each index)
3. ✅ Field catalog (all fields per index)
4. ✅ Field cardinality analysis (how unique is each field?)
5. ✅ Data age report (how fresh is the data?)
6. ✅ Profiling document (summary for team)

## Prerequisites

- Search access to all four indexes
- Familiarity with basic Splunk queries
- Time window: Last 30 days of data

## Step-by-Step Walkthrough

### Step 1: Verify Indexes Exist & Have Data (15 minutes)

Run this query in Splunk search to verify your indexes:

```spl
index=netops OR index=netauth OR index=osnix OR index=netfw
| stats count by index
| sort - count
```

**What to look for**:
- All four indexes appear with counts > 0
- Note the relative volumes (which has the most data?)

**Expected output** (example):
```
index    count
osnix    3,500,000
netfw    2,500,000
netops   500,000
netauth  1,000,000
```

**If an index is empty**:
- Confirm with your team that data should be there
- Check if data is older than 30 days
- Verify index is spelled correctly

### Step 2: Daily Event Volume (20 minutes)

For each index, understand daily volume:

```spl
index=netops
| stats count by date_hour
| timechart sum(count) as event_count span=1d
```

Run this for each index: `netops`, `netauth`, `osnix`, `netfw`

**What to note**:
- Is volume consistent day-to-day? (if not, why?)
- Any spikes or gaps?
- Typical daily volume for each index

**Save this data**: Document the average daily volume for each index

**Example**:
```
netops: avg 500K/day, range 450K-600K
netauth: avg 1M/day, steady
osnix: avg 3.5M/day, spikes on Sundays to 4M
netfw: avg 2.5M/day, consistent
```

### Step 3: Identify Data Sources (30 minutes)

Find where data comes from:

```spl
index=netops
| stats count by source, sourcetype
| sort - count
| head 20
```

Run for each index.

**What to document**:
- Top 10 sources per index
- Top 10 sourcetypes per index
- Understand why those sources matter
- How many unique sources/sourcetypes?

**Example output for netfw**:
```
source              sourcetype          count
firewall01.local    syslog:firewall     800K
firewall02.local    syslog:firewall     750K
firewall03.local    syslog:firewall     850K
palo_alto_log       paloaltonetworks    50K
fortinet_export     fortinet_log        50K
```

**Key questions**:
- Are all sources expected?
- Any unknown or suspicious sources?
- Are multiple appliances sending the same type of data?

### Step 4: Field Inventory (45 minutes)

Discover all fields in each index:

```spl
index=netops
| fields - _raw, _time, _indextime, timestamp
| fieldstats count
| stats list(field) as fields by count
| eval field_count=mvcount(fields)
| table field_count, fields
| sort - field_count
```

Better approach - just list fields:

```spl
index=netops
| stats count
| fields -_*
```

Actually, the easiest way is to look at the fields sidebar in the UI for each index, or use:

```spl
index=netops
| head 10000
| fields - _raw
| foreach * [stats count(<<FIELD>>) as count_<<FIELD>>, approx_distinct_values(<<FIELD>>) as cardinality_<<FIELD>>]
```

**Simpler approach** - use this to get field cardinality:

```spl
index=netops
| stats count
| eval a=1
| map search="search index=netops | stats count(distinct $field$) as $field$" field=src_ip
```

**Best practical approach** - for each index:

```spl
index=netops
| fieldsummary
| table field, count, distinct_count, max_value, min_value
| sort - count
```

**What to document**:
- Total number of fields per index
- Top 20 fields by frequency
- Fields that appear in almost all events vs rarely
- High cardinality fields (many unique values)

**Example output**:
```
index=netops fieldsummary shows:
- 95 total fields
- Top 5: host (100%), event_type (98%), severity (95%), message (92%), src_ip (88%)
- High cardinality: src_ip, dest_ip, process_name
- Low cardinality: severity (5 values), status (3 values)
```

### Step 5: Data Freshness (15 minutes)

Check how recent the data is:

```spl
index=netops
| stats max(_time) as latest_time
| convert ctime(latest_time)
```

Also check age distribution:

```spl
index=netops
| stats count
| eval time_ago_sec=now()-_time
| eval time_ago_days=round(time_ago_sec/86400, 2)
| stats count by time_ago_days
| timechart sum(count) span=1d
```

**What to look for**:
- Is latest data from today? Yesterday?
- Is there data older than 30 days?
- Are there gaps in data?

**Document**:
```
netops: latest event 2 min ago, consistent ingestion
netfw: latest event 5 min ago, normal lag
```

### Step 6: Event Size & Format (20 minutes)

Understand typical event structure:

```spl
index=netops
| head 10
| fields _raw
```

Manually review 10 raw events from each index.

**Questions to answer**:
- What format? (syslog, JSON, CSV, plaintext?)
- How many fields typically present?
- Any obvious parsing issues?
- Consistent format or mixed?

**Example findings**:
```
netops: Mix of syslog (60%) and JSON (40%), mostly consistent
netauth: 90% JSON from AD, 10% plaintext from RADIUS
osnix: 95% syslog from various sources, some malformed
netfw: 100% vendor-specific logs from appliances
```

### Step 7: Create Profiling Document

Using a template, document your findings:

```markdown
# Index Profiling Report
Date: October 2025
Period Analyzed: Last 30 days

## Executive Summary
- Total events: 7.5M/day across all indexes
- 4 indexes, 12 data sources, ~200 fields total
- Data freshness: 0-5 minutes (good)
- Quality: ~5% with parsing issues (to address later)

## Index: netops
- Daily Volume: 500K events/day
- Top Sources:
  - router01.local (syslog) - 250K/day
  - switch-core01.local (syslog) - 150K/day
  - netapp-storage.local (syslog) - 100K/day
- Format: Mostly syslog with embedded JSON
- Fields: 45 unique fields
- Freshness: Latest data 2 minutes ago
- Notable: Consistent format from network equipment

## Index: netauth
- Daily Volume: 1M events/day
- Top Sources:
  - dc1.company.local (Windows Event Log) - 700K/day
  - radius-server01.local (radius) - 300K/day
- Format: JSON from AD, plaintext from RADIUS
- Fields: 25 unique fields (but inconsistent naming)
- Freshness: Latest data 1 minute ago
- Notable: Different field names between AD and RADIUS

## Index: osnix
- Daily Volume: 3.5M events/day (our largest)
- Top Sources: 200+ different linux servers
- Format: 95% syslog, 5% application logs
- Fields: 55 unique fields
- Freshness: Latest data 3 minutes ago
- Notable: High volume, very high cardinality (many sources)

## Index: netfw
- Daily Volume: 2.5M events/day
- Top Sources:
  - palo-alto-1.local (Palo Alto) - 1.2M/day
  - fortinet-1.local (Fortinet) - 800K/day
  - checkpoint-1.local (Check Point) - 500K/day
- Format: Vendor-specific (each appliance different)
- Fields: 60+ unique fields
- Freshness: Latest data 5 minutes ago
- Notable: Different parsing per vendor, high volume

## Next Steps
1. Phase 2: Classify events (what types exist?)
2. Phase 3: Standardize fields (naming consistency)
3. Phase 4: Create data models
```

## Queries Reference

Save these queries for easy access. They're in the `queries/index-profiling/` folder.

### Count all events by index
```spl
index=netops OR index=netauth OR index=osnix OR index=netfw
| stats count by index
```

### Daily volume trend (chart)
```spl
index=netops
| timechart count span=1d
```

### Top sources
```spl
index=netops
| top 20 source, sourcetype
```

### Field count by index
```spl
index=netops
| fieldsummary
| stats count
```

### Data age
```spl
index=netops
| stats max(_time) as latest
| convert ctime(latest)
```

## Common Findings & What They Mean

| Finding | Interpretation | Next Action |
|---------|-----------------|-------------|
| One index has 80% of events | May need dedicated investigation | Profile high-volume index deeply |
| Mixed syslog and JSON in one index | Sources configured differently | Plan standardization in Phase 2 |
| High cardinality in one field | Could be host, IP, or process | Document for Phase 3 (data model) |
| Data older than 30 days | Long retention | Check if intentional or misconfigured |
| Gaps in data | Possible collection issues | Document and investigate sources |
| Different field names for same concept | Common problem | Fix in Phase 2 field standardization |

## Deliverables Checklist

By end of Phase 1, you should have:

- [ ] Query results for event count per index
- [ ] Daily volume trends for each index (last 30 days)
- [ ] Source and sourcetype inventory (top 20 per index)
- [ ] Field list and cardinality per index
- [ ] Sample raw events from each index
- [ ] Data freshness confirmation
- [ ] Written profiling report (1-2 pages)
- [ ] Questions documented for Phase 2

## Timeline

**Week 1**:
- Days 1-2: Run all queries, document results (4-5 hours)
- Days 3-5: Review findings, sample raw data (2-3 hours)

**Week 2**:
- Days 1-3: Create profiling report, document notes (2-3 hours)
- Days 4-5: Review with team, prepare for Phase 2 (1-2 hours)

## Troubleshooting

**Query times out**
- Try limiting time range: `earliest=-7d` instead of default
- Try sampling: `| sample 10000` to reduce data

**Can't see fields**
- Make sure you have search permission for the index
- Check that index has data in your time range
- Use `| fields -_*` to hide internal fields

**Field list is too long**
- Focus on top 50 fields first
- Filter out internal fields: `fieldsummary | search NOT field=_*`

## What's Next?

Once you complete Phase 1:
1. ✅ You understand what data you have
2. ⏭️ Move to Phase 2: [02-field-discovery.md](02-field-discovery.md)
3. In Phase 2: Define what these events mean (event typing)

---

**Tip**: Keep all your profiling queries and results. You'll reference them in later phases when building data models.
