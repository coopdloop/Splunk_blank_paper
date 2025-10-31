# Extending the Framework to All 7 Indexes

**Purpose**: Guide for extending the framework from the core 4 indexes (netfw, netauth, osnix, netops) to include secondary indexes (ib_dns_capture, ib_syslog, main).

## Overview

The framework includes templates and examples for 4 core indexes. This guide shows how to extend the approach to the 3 additional indexes.

## Index Grouping Strategy

### Tier 1: Core Indexes (Weeks 1-6)
Start with these in Phases 1-3:
- **netfw** - Firewall/security events
- **netauth** - Authentication events
- **osnix** - Operating system/unix events
- **netops** - Network operations events

**Why**: These are the primary operational and security indexes with clear data types and high value.

### Tier 2: Secondary Indexes (Weeks 5-8)
Add these in Phases 3-4:
- **ib_dns_capture** - DNS query/response logs
- **ib_syslog** - Syslog aggregation

**Why**: High volume but secondary priority. DNS is specialized, syslog is aggregation point.

### Tier 3: Catch-All (Week 2 onwards)
Monitor throughout:
- **main** - Default/miscellaneous index

**Why**: Minimize and reroute. This is where unclassified data lands.

## Phase 1: Index Profiling - Extending to All 7

**For the 3 additional indexes**, run the same profiling queries:

### ib_dns_capture Profiling

```spl
# DNS Capture - Overall count
index=ib_dns_capture
| stats count
| eval daily_avg=round(count/30)
| fields daily_avg

# DNS Query types
index=ib_dns_capture
| stats count by record_type, response_code
| sort - count
| head 20

# DNS Sources
index=ib_dns_capture
| top 20 source, sourcetype

# DNS Field completeness
index=ib_dns_capture
| fieldsummary
| table field, count, distinct_count, percentage
| sort - count
| head 20
```

**Key findings to document**:
- Daily query volume
- Dominant record types (A, AAAA, MX, NS, etc.)
- Response code distribution
- Top queried domains
- Field completeness

### ib_syslog Profiling

```spl
# Syslog Capture - Overall count
index=ib_syslog
| stats count
| eval daily_avg=round(count/30)
| fields daily_avg

# Syslog by host/source
index=ib_syslog
| top 20 host, source, sourcetype

# Syslog severity distribution
index=ib_syslog
| stats count by severity, host
| sort - count
| head 20

# Syslog fields
index=ib_syslog
| fieldsummary
| table field, count, distinct_count, percentage
| sort - count
| head 20
```

**Key findings to document**:
- Syslog volume and sources
- Host/source breakdown
- Severity distribution
- Field consistency
- Forwarding patterns

### main Index Profiling

```spl
# Main index - Overall count
index=main
| stats count
| eval daily_avg=round(count/30)
| fields daily_avg

# What's in main?
index=main
| stats count by source, sourcetype
| sort - count
| head 20

# Field patterns
index=main
| fieldsummary
| table field, count, distinct_count, percentage
| sort - count
| head 20

# Try to identify event types
index=main
| head 100
| fields _raw
```

**Key findings to document**:
- Why events are going to main
- Unmatched sourcetypes
- Sources that should be rerouted
- Routing rules needed

## Phase 2: Event Typing - Secondary Indexes

### ib_dns_capture Event Types

```spl
# Successful queries
index=ib_dns_capture response_code=0
| stats count by record_type

# Failed queries
index=ib_dns_capture response_code!=0
| stats count by response_code
| sort - count
```

**Define event types**:
- **dns_query_success**: response_code=0 or "NOERROR"
- **dns_query_failure**: response_code!=0
- **dns_nxdomain**: response_code="NXDOMAIN"
- **dns_refused**: response_code="REFUSED"

### ib_syslog Event Types

Syslog is an aggregation point, so event types depend on what's being syslogged:

```spl
# Identify syslog sources
index=ib_syslog
| stats count by source, sourcetype
| sort - count
| head 20

# For each source, determine event types
# Examples:
# - If from firewall: same as netfw types
# - If from host: same as osnix types
# - If from network device: same as netops types
```

**Strategy**:
- Identify source of syslog
- Map to appropriate event type from core indexes
- Plan to reroute to proper index (not ib_syslog)
- Tag with "syslog_intermediate" during reroute

### main Index - Event Type Handling

Create a catch-all category:

**Event types**:
- **unknown**: Unclassified data
- **misrouted**: Data that should be elsewhere
- **miscellaneous**: Intentional catch-all

```spl
# Identify candidates for rerouting
index=main source::*firewall*
| head 100
| fields _raw
# -> Should go to netfw

index=main source::*dns*
| head 100
| fields _raw
# -> Should go to ib_dns_capture
```

## Phase 2c: Tagging Strategy - Secondary Indexes

### Tags for ib_dns_capture

```csv
tag_name,category,description
dns,domain,"DNS related events"
dns_query,event_category,"DNS query event"
dns_response,event_category,"DNS response event"
dns_success,action,"Query succeeded"
dns_failure,action,"Query failed"
dns_nxdomain,action,"Domain does not exist"
high_volume,technical,"DNS is naturally high volume"
cache_hit,technical,"Response from cache"
cache_miss,technical,"Response from authoritative"
internal_query,technical,"Internal DNS query"
external_query,technical,"External DNS query"
```

### Tags for ib_syslog

```csv
tag_name,category,description
syslog,domain,"Syslog aggregation event"
syslog_intermediate,technical,"Temporary - plan to reroute"
forwarded,technical,"Forwarded from another source"
```

### Tags for main

```csv
tag_name,category,description
unclassified,event_category,"Event type unknown"
misrouted,technical,"In wrong index - needs rerouting"
catch_all,domain,"Default index event"
```

## Phase 3: Data Modeling - Secondary Indexes

### ib_dns_capture Data Model

**Objects to create**:

```
ib_dns_model
├── DNS_Queries
│   ├── query_name (required)
│   ├── record_type (required)
│   ├── response_code (required)
│   ├── src_ip (optional)
│   ├── response_time_ms (calculated)
│   └── is_successful (calculated)
│
├── DNS_Failures
│   ├── query_name (required)
│   ├── failure_code (required)
│   ├── src_ip (optional)
│   └── timestamp
│
└── DNS_Performance
    ├── query_name
    ├── response_time_ms (calculated)
    ├── is_slow (calculated - > 1000ms)
    └── timestamp
```

**Base searches**:
```spl
# DNS_Queries
index=ib_dns_capture response_code IN (0, "NOERROR")

# DNS_Failures
index=ib_dns_capture response_code NOT IN (0, "NOERROR")

# DNS_Performance
index=ib_dns_capture | where response_time_ms > 0
```

### ib_syslog Data Model

Keep minimal - plan to reroute instead of accelerate:

```
ib_syslog_model
├── Syslog_Events (minimal)
│   ├── host (required)
│   ├── source (required)
│   ├── severity
│   └── timestamp
```

**Recommendation**: Don't accelerate. Instead:
1. Focus on rerouting to proper indexes
2. Keep ib_syslog as aggregation point only
3. Add field extraction for routing

### main Index Data Model

Also keep minimal:

```
main_model
├── Unclassified_Events
│   ├── source (required)
│   ├── sourcetype (required)
│   └── timestamp
```

**Strategy**:
- Identify patterns
- Create routing rules
- Minimize what stays in main

## Phase 4: Quality Checks - All Indexes

### ib_dns_capture Quality

```spl
# Completeness
index=ib_dns_capture
| stats count,
  count(eval(isnotnull(query_name))) as has_query,
  count(eval(isnotnull(response_code))) as has_response
| eval query_completeness=round(has_query/count*100),
       response_completeness=round(has_response/count*100)

# Correctness - Response codes
index=ib_dns_capture
| stats count,
  count(eval(response_code IN (0, "NOERROR", "NXDOMAIN", "REFUSED", "SERVFAIL"))) as valid_codes
| eval code_validity=round(valid_codes/count*100)

# Performance
index=ib_dns_capture
| stats avg(response_time_ms) as avg_response_time,
        max(response_time_ms) as max_response_time,
        count(eval(response_time_ms > 1000)) as slow_queries
| eval slow_pct=round(slow_queries/count*100, 2)
```

### ib_syslog Quality

```spl
# Source identification
index=ib_syslog
| stats count by source
| eval source_identified=if(source!="unknown", 1, 0)
| stats sum(source_identified) as identified, count as total
| eval identification_pct=round(identified/total*100)

# Severity consistency
index=ib_syslog
| stats count(eval(severity IN ("info", "warning", "error", "critical"))) as valid,
        count as total
| eval severity_validity=round(valid/total*100)
```

### main Index Quality

```spl
# How much is in main?
index=main earliest=-7d
| stats count as main_count

# Compare to other indexes
| appendcols [
  search (index=netfw OR index=netauth OR index=osnix OR index=netops OR
          index=ib_dns_capture OR index=ib_syslog) earliest=-7d
  | stats count as other_count
]

| eval main_pct=round(main_count/(main_count+other_count)*100),
       goal="<2% in main"
```

**Quality target**: < 2% of all events in main index

## Implementation Timeline

### Week 2 (Phase 1): Profile All 7
- Profile core 4 indexes (days 1-3)
- Profile ib_dns_capture (day 4)
- Profile ib_syslog and main (day 5)

### Week 3-4 (Phase 2): Classify Core + Begin Secondary
- Classify core 4 completely (weeks 3-4)
- Plan event types for ib_dns_capture and ib_syslog (week 4)
- Begin rerouting plan for main (week 4)

### Week 5-6 (Phase 3): Models for All
- Accelerate core 4 data models (weeks 5-6)
- Create ib_dns_capture model (week 6)
- Keep ib_syslog and main minimal (week 6)

### Week 7-8 (Phase 4): Quality Monitoring
- Quality checks for all 7 (weeks 7-8)
- Focus on minimizing main (weeks 7-8)
- Plan rerouting fixes (week 8)

## Customization Points

**For your environment**:

1. **Adjust event type counts**
   - DNS may have different record types than shown
   - Syslog sources vary widely
   - main may have specific patterns

2. **Update field names**
   - DNS: query_name, record_type, response_code may be different
   - Adjust `templates/field-mapping.csv`

3. **Set quality thresholds**
   - DNS response time target: adjust > 1000ms threshold
   - Syslog: depends on sources
   - main: set aggressive rerouting target

4. **Plan for rerouting**
   - Identify main sources sending to wrong index
   - Create transforms.conf rules
   - Test before production

## See Also

- [INDEX_REFERENCE.md](../INDEX_REFERENCE.md) - Full index descriptions
- [01-index-profiling.md](01-index-profiling.md) - Profiling methodology
- [03-event-typing.md](03-event-typing.md) - Event type definition
- [04-tagging-strategy.md](04-tagging-strategy.md) - Tagging approach
- [05-data-models.md](05-data-models.md) - Data model building

---

**Note**: This guide is supplementary to the main framework. Start with the core 4 indexes, then extend using patterns shown here.
