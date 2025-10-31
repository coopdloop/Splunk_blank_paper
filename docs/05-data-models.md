# Phase 3: Building Accelerated Data Models

**Phase**: 3 of 4
**Duration**: Weeks 5-6
**Time Commitment**: 10-15 hours
**Skill Level**: Intermediate-Advanced

## Goal

Create accelerated data models for each index that enable:
- Fast search performance (10-100x faster)
- Easy data exploration without complex SPL
- Consistent field naming and relationships
- Foundation for dashboards and visualizations

## Why This Matters

**Without data models**:
- Analysts write complex queries
- Searches take minutes
- Inconsistent field naming causes errors
- New team members struggle

**With data models**:
- Users build dashboards by clicking
- Searches return in seconds
- Consistent field names everywhere
- Self-service analytics enabled

## What is a Data Model?

A data model is a structured definition of:
1. **Objects**: Groups of related events (e.g., "authentication", "network_flow")
2. **Datasets**: Collections of events organized by objects
3. **Calculated fields**: Derived fields (e.g., response_time = end_time - start_time)
4. **Accelerations**: Pre-computed indexes for fast searching

## Outputs of This Phase

1. ✅ 4 Accelerated data models (one per index)
2. ✅ Event objects within each model
3. ✅ Calculated fields
4. ✅ Data model acceleration enabled
5. ✅ Data model documentation

## Step 1: Plan Data Model Structure (60 minutes)

For each index, decide on objects and datasets.

### netops Data Model

**Objects**:
1. **Interface_Changes**: Link up/down events
2. **Performance_Metrics**: CPU, memory, utilization
3. **Configuration_Changes**: Config modifications
4. **Routing_Events**: BGP, OSPF changes
5. **Errors**: Error and warning events

Structure:
```
netops_datamodel
├── Interface_Changes
│   ├── host (required)
│   ├── interface
│   ├── state (up/down)
│   └── timestamp
├── Performance_Metrics
│   ├── host (required)
│   ├── metric_name
│   ├── metric_value (calculated)
│   └── threshold_exceeded (calculated)
└── Configuration_Changes
    ├── host
    ├── admin
    ├── change_type
    └── timestamp
```

### netauth Data Model

**Objects**:
1. **Authentication_Events**: Login success/failure
2. **MFA_Events**: Multi-factor authentication
3. **Account_Management**: Password changes, account creates/deletes
4. **Privilege_Changes**: Role changes, privilege escalations

Structure:
```
netauth_datamodel
├── Authentication_Events
│   ├── user (required)
│   ├── src_ip
│   ├── auth_method
│   ├── status (required)
│   └── timestamp
├── MFA_Events
│   ├── user (required)
│   ├── mfa_method
│   ├── status
│   └── challenge_time_seconds (calculated)
└── Account_Management
    ├── user
    ├── action_type
    ├── admin
    └── timestamp
```

### osnix Data Model

**Objects**:
1. **Process_Lifecycle**: Process start/stop/error
2. **User_Access**: SSH login, file access
3. **Privilege_Escalation**: Sudo, su usage
4. **Service_Events**: Service start/stop
5. **System_Events**: Boot, reboot, shutdown

Structure:
```
osnix_datamodel
├── Process_Lifecycle
│   ├── host (required)
│   ├── process_name (required)
│   ├── process_id
│   ├── user
│   ├── exit_code
│   ├── runtime_seconds (calculated)
│   └── timestamp
├── User_Access
│   ├── host (required)
│   ├── user (required)
│   ├── action_type
│   ├── src_ip
│   └── timestamp
└── Privilege_Escalation
    ├── host
    ├── user
    ├── command
    ├── status
    └── timestamp
```

### netfw Data Model

**Objects**:
1. **Traffic_Events**: Allow/deny traffic
2. **Threat_Events**: Malware/intrusion detection
3. **VPN_Events**: VPN connections
4. **Policy_Events**: Policy changes

Structure:
```
netfw_datamodel
├── Traffic_Events
│   ├── src_ip (required)
│   ├── dest_ip (required)
│   ├── dest_port
│   ├── protocol
│   ├── action (required)
│   ├── bytes_in
│   ├── bytes_out
│   ├── duration_seconds (calculated)
│   ├── is_internal (calculated)
│   └── timestamp
├── Threat_Events
│   ├── src_ip
│   ├── threat_name
│   ├── threat_severity
│   ├── action
│   └── timestamp
└── VPN_Events
    ├── user
    ├── vpn_gateway
    ├── status
    ├── duration_seconds (calculated)
    └── timestamp
```

## Step 2: Create Data Model Configuration Files

Data models in Splunk are defined in `.conf` files. Create one per index.

### Create: data-models/netops-datamodel.conf

```conf
[datamodel_id]
datamodel = netops_model
display_name = Network Operations
description = Network device operations, performance, and changes

[source::netops]
default_workgroup = netops_workgroup

[event]
event_name = Interface_Changes
event_alias = interface_state_change
search_key = host, interface

[event]
event_name = Performance_Metrics
event_alias = perf_metric
search_key = host, metric_name

[event]
event_name = Configuration_Changes
event_alias = config_change
search_key = host

[event]
event_name = Routing_Events
event_alias = routing_change
search_key = host

[event]
event_name = Errors
event_alias = error
search_key = host, severity

# Calculated fields
[field]
field_name = is_critical_severity
expression = if(severity IN ("critical", "high"), 1, 0)

[field]
field_name = time_since_event
expression = now() - _time

[field]
field_name = metric_numeric
expression = tonumber(metric_value)

[interaction]
interaction_name = Performance_to_Event
search_constraints = host, _time
```

### Create: data-models/netauth-datamodel.conf

```conf
[datamodel_id]
datamodel = netauth_model
display_name = Network Authentication
description = Authentication events, MFA, and account management

[source::netauth]
default_workgroup = netauth_workgroup

[event]
event_name = Authentication_Events
event_alias = auth
search_key = user, src_ip, status

[event]
event_name = MFA_Events
event_alias = mfa
search_key = user, mfa_method

[event]
event_name = Account_Management
event_alias = account_mgmt
search_key = user

[event]
event_name = Privilege_Changes
event_alias = privilege
search_key = user

# Calculated fields
[field]
field_name = auth_success
expression = if(status="success", 1, 0)

[field]
field_name = auth_failure
expression = if(status="failure", 1, 0)

[field]
field_name = days_since_login
expression = (now() - _time) / 86400

[field]
field_name = is_service_account
expression = if(user IN ("system", "root", "admin"), 1, 0)

[interaction]
interaction_name = Auth_to_Account
search_constraints = user, _time
```

### Create: data-models/osnix-datamodel.conf

```conf
[datamodel_id]
datamodel = osnix_model
display_name = Operating System / Unix
description = System events, process lifecycle, user access

[source::osnix]
default_workgroup = osnix_workgroup

[event]
event_name = Process_Lifecycle
event_alias = process
search_key = host, process_name, process_id

[event]
event_name = User_Access
event_alias = access
search_key = host, user

[event]
event_name = Privilege_Escalation
event_alias = escalation
search_key = host, user

[event]
event_name = Service_Events
event_alias = service
search_key = host, service_name

[event]
event_name = System_Events
event_alias = system
search_key = host

# Calculated fields
[field]
field_name = process_success
expression = if(exit_code=0, 1, 0)

[field]
field_name = process_failed
expression = if(exit_code!=0, 1, 0)

[field]
field_name = runtime_minutes
expression = round(runtime_seconds / 60, 2)

[field]
field_name = is_root_action
expression = if(user="root", 1, 0)

[field]
field_name = is_suspicious_process
expression = if(process_name IN ("bash", "sh", "nc", "curl"), 1, 0)

[interaction]
interaction_name = Process_to_User
search_constraints = host, user, _time
```

### Create: data-models/netfw-datamodel.conf

```conf
[datamodel_id]
datamodel = netfw_model
display_name = Network Firewall
description = Firewall traffic, threats, policies, and VPN events

[source::netfw]
default_workgroup = netfw_workgroup

[event]
event_name = Traffic_Events
event_alias = traffic
search_key = src_ip, dest_ip, dest_port

[event]
event_name = Threat_Events
event_alias = threat
search_key = src_ip, threat_name

[event]
event_name = VPN_Events
event_alias = vpn
search_key = user, vpn_gateway

[event]
event_name = Policy_Events
event_alias = policy
search_key = host

# Calculated fields
[field]
field_name = is_internal_source
expression = if(match(src_ip, "^(192\.168|10\.|172\.1[6-9]\.|172\.2[0-9]\.|172\.3[01]\.)"), 1, 0)

[field]
field_name = is_internal_dest
expression = if(match(dest_ip, "^(192\.168|10\.|172\.1[6-9]\.|172\.2[0-9]\.|172\.3[01]\.)"), 1, 0)

[field]
field_name = traffic_type
expression = if(is_internal_source=1 AND is_internal_dest=1, "internal", if(is_internal_source=1, "outbound", if(is_internal_dest=1, "inbound", "external")))

[field]
field_name = duration_minutes
expression = round(duration_seconds / 60, 2)

[field]
field_name = total_bytes
expression = tonumber(bytes_in) + tonumber(bytes_out)

[field]
field_name = bytes_mb
expression = round(total_bytes / 1048576, 2)

[field]
field_name = is_high_volume
expression = if(bytes_mb > 1000, 1, 0)

[field]
field_name = threat_severity_numeric
expression = case(threat_severity="critical", 4, threat_severity="high", 3, threat_severity="medium", 2, threat_severity="low", 1, 0)

[interaction]
interaction_name = Traffic_to_Threat
search_constraints = src_ip, dest_ip, _time
```

## Step 3: Create Data Model Objects (120 minutes)

In Splunk, navigate to **Settings → Data Models** and create each object.

For each index, create objects following this pattern:

### Example: netfw Traffic_Events Object

**Base Search**:
```spl
index=netfw action IN (allow, deny, drop)
```

**Fields to Add**:
- src_ip (required)
- dest_ip (required)
- dest_port (optional)
- protocol (optional)
- action (required)
- bytes_in (optional)
- bytes_out (optional)
- threat_severity (optional)
- timestamp (required)

**Calculated Fields**:
```
duration_minutes = round((end_time - start_time) / 60, 2)
is_internal_source = if(match(src_ip, "^(192\.168|10\.)"), 1, 0)
is_internal_dest = if(match(dest_ip, "^(192\.168|10\.)"), 1, 0)
total_bytes = bytes_in + bytes_out
```

### Example: netauth Authentication_Events Object

**Base Search**:
```spl
index=netauth event_type IN (login, authentication)
```

**Fields to Add**:
- user (required)
- src_ip (required)
- auth_method (optional)
- status (required)
- mfa_used (optional)
- timestamp (required)

**Calculated Fields**:
```
auth_success = if(status="success", 1, 0)
auth_failure = if(status="failure", 1, 0)
failure_reason = case(status="failure" AND attempts > 3, "too_many_attempts", status="failure" AND locked="true", "account_locked", 1, "unknown")
```

## Step 4: Enable Acceleration (30 minutes)

Acceleration pre-computes searches for fast results.

**In Splunk UI**:
1. Settings → Data Models
2. Select data model
3. For each object, click ⚙ (settings)
4. Check "Accelerate"
5. Set acceleration window to last 7-30 days (depending on data volume)

**Speed Improvement**:
- Without acceleration: Full data scan (slow)
- With acceleration: Pre-computed index (fast)
- Typical: 1000x faster searches

**Cost**: Additional disk space (usually 10-20% of raw data)

## Step 5: Test Data Models (60 minutes)

Create test searches using each data model:

```spl
# Test netfw model - Traffic events
| datamodel netfw_model Traffic_Events
| search src_ip=192.168.*
| stats count by action
```

```spl
# Test netauth model - Authentication
| datamodel netauth_model Authentication_Events
| search status="failure"
| stats count by user
```

```spl
# Test osnix model - Processes
| datamodel osnix_model Process_Lifecycle
| search process_name=sshd
| stats count by host
```

**Check**:
- ✅ Results appear correct?
- ✅ Search completes in < 5 seconds?
- ✅ All expected fields present?
- ✅ Calculated fields working?

## Step 6: Create Data Model Dashboard (45 minutes)

Create a dashboard for data model exploration:

```xml
<dashboard>
  <label>Data Model Overview</label>
  <description>View data from accelerated data models</description>

  <row>
    <panel>
      <title>Network Firewall Traffic by Action</title>
      <chart>
        <search>
          <query>| datamodel netfw_model Traffic_Events | search
| stats count by action</query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">pie</option>
      </chart>
    </panel>
    <panel>
      <title>Authentication Success/Failure</title>
      <chart>
        <search>
          <query>| datamodel netauth_model Authentication_Events | search
| stats count by status</query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
      </chart>
    </panel>
  </row>

  <row>
    <panel>
      <title>Top Processes by Host</title>
      <table>
        <search>
          <query>| datamodel osnix_model Process_Lifecycle
| search process_failed=1
| stats count by host, process_name
| sort - count | head 20</query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Step 7: Document Data Models (45 minutes)

Create documentation: `docs/05a-data-model-reference.md`

```markdown
# Data Model Reference

## netfw_model (Network Firewall)

### Overview
- **Status**: Accelerated
- **Last Updated**: October 2025
- **Objects**: 4 (Traffic, Threats, VPN, Policy)

### Traffic_Events Object
**Purpose**: Network firewall traffic logs (allow/block)
**Base Search**: `index=netfw action IN (allow, deny, drop)`
**Key Fields**:
- src_ip: Source IP address
- dest_ip: Destination IP address
- dest_port: Destination port (calculated if needed)
- protocol: tcp/udp/icmp
- action: allow/deny/drop
- bytes_in/bytes_out: Data transferred

**Calculated Fields**:
- is_internal_source: 1 if internal IP, 0 if external
- is_internal_dest: 1 if internal IP, 0 if external
- traffic_type: internal/inbound/outbound/external
- total_bytes: Sum of bytes in and out
- is_high_volume: 1 if > 1000MB transferred

**Example Searches**:
```spl
| datamodel netfw_model Traffic_Events
| search is_internal_source=1
| stats count by dest_ip

| datamodel netfw_model Traffic_Events
| search action=deny
| stats sum(total_bytes) by src_ip

| datamodel netfw_model Traffic_Events
| search is_high_volume=1
| timechart count
```

### Threat_Events Object
[Similar structure for threats...]

## netauth_model (Authentication)

### Authentication_Events Object
[Details...]

## osnix_model (Operating System)

### Process_Lifecycle Object
[Details...]

## netops_model (Network Operations)

### Performance_Metrics Object
[Details...]
```

## Deliverables Checklist

By end of Phase 3 (Data Models), you should have:

- [ ] Data model architecture documented
- [ ] 4 data model configuration files created
- [ ] All objects defined in Splunk UI
- [ ] Calculated fields added
- [ ] Acceleration enabled on all objects
- [ ] Test queries run successfully
- [ ] Data model dashboard created
- [ ] Performance metrics documented (query times)
- [ ] Data model reference guide written

## Performance Expectations

**With acceleration enabled**:
- Basic searches: < 1 second
- Complex searches: 2-5 seconds
- Aggregations: < 3 seconds

**Disk usage**:
- Acceleration typically adds 10-20% to raw data size
- Cost: ~$0.05-0.10 per MB per month

## Troubleshooting

**Search still slow?**
- Check acceleration status: ⚙ → Check acceleration progress
- Wait for acceleration to complete (first run takes time)
- Verify object definition is correct

**Missing fields?**
- Add to object definition
- Ensure field names match exactly
- Check field extraction isn't failing

**High disk usage?**
- Reduce acceleration window (7d vs 30d)
- Remove less-used objects from acceleration
- Archive old data

## Next Steps

Once you complete data models:
1. ✅ Your data is organized and fast to search
2. ⏭️ Move to Phase 4: [06-quality-checks.md](06-quality-checks.md)
3. In Phase 4: Build quality monitoring

---

**Tip**: After creating data models, analytics team can build dashboards without writing SPL. They just select fields from the data model!
