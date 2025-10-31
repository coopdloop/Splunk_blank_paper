# Phase 2b: Event Typing & Classification

**Phase**: 2 of 4 (Part 2)
**Duration**: Weeks 3-4 (concurrent with Phase 2a)
**Time Commitment**: 4-6 hours
**Skill Level**: Intermediate

## Goal

Define event types for each index. An event type is a classification that groups similar events. For example:
- In netauth: "login_success", "login_failure", "password_change"
- In netfw: "traffic_allowed", "traffic_blocked", "policy_change"
- In osnix: "process_start", "privilege_escalation", "file_access"

## Why This Matters

Event types let you:
- Group related events for analysis
- Apply consistent rules to similar events
- Build data models that make sense
- Tag events appropriately
- Create meaningful dashboards

## Outputs of This Phase

1. ✅ Event type catalog (list of all event types per index)
2. ✅ Event type definitions (what defines each type?)
3. ✅ Detection rules (how to identify each type in data?)
4. ✅ Field requirements per event type (which fields required?)

## Step-by-Step Walkthrough

### Step 1: Sample Events from Each Index (45 minutes)

Get sample events from each index and review them:

```spl
index=netops
| head 50
| fields _raw
```

Save the raw events and manually review them. Ask:
- What kinds of things are happening?
- What patterns do you see?
- Can you group similar events together?

Do this for all four indexes.

**For netops**, you might see:
```
Oct 31 12:45:22 router01 link up on interface GigabitEthernet0/0/1
Oct 31 12:45:23 switch01 CPU usage: 45%
Oct 31 12:46:01 firewall01 configuration changed by admin
Oct 31 12:46:45 router02 BGP neighbor 10.0.0.1 went down
```

Events cluster into types: "link_up", "interface_error", "config_change", "bgp_change"

**For netauth**, you might see:
```
Oct 31 12:45:22 DC1 user jsmith login success from 192.168.1.100
Oct 31 12:45:45 DC1 user admin login failed from 192.168.1.50 (3 attempts)
Oct 31 12:46:00 RADIUS user guest login success (MFA passed)
Oct 31 12:46:30 DC1 user jsmith password changed
Oct 31 12:47:00 DC1 user guest account locked after 5 failed attempts
```

Events cluster into: "login_success", "login_failure", "mfa_event", "password_change", "account_lockout"

### Step 2: Define Event Types for Each Index (90 minutes)

For each index, document the event types you identified:

#### netops Event Types

```markdown
## Index: netops

### Link Change Events
- **Event Type**: link_state_change
- **Description**: Interface went up or down
- **Frequency**: 5% of events
- **Key Fields**: host, interface, state (up/down)
- **Detection Rule**: "link up" OR "link down" OR "interface up" OR "interface down"
- **Example**: "interface GigabitEthernet0/0/1 is up"

### Performance Events
- **Event Type**: performance_metric
- **Description**: CPU, memory, interface utilization
- **Frequency**: 40% of events
- **Key Fields**: host, metric_name, metric_value, threshold
- **Detection Rule**: "CPU" OR "memory" OR "utilization" OR "bandwidth"
- **Example**: "CPU usage 45%"

### Configuration Change
- **Event Type**: config_change
- **Description**: Configuration modified
- **Frequency**: 5% of events
- **Key Fields**: host, admin, change_type, object
- **Detection Rule**: "configuration changed" OR "config updated"
- **Example**: "configuration changed by admin"

### Routing Events
- **Event Type**: routing_change
- **Description**: BGP, OSPF, or other routing changes
- **Frequency**: 8% of events
- **Key Fields**: host, protocol, neighbor, state
- **Detection Rule**: "BGP" OR "OSPF" OR "neighbor" with "up" OR "down"
- **Example**: "BGP neighbor went down"

### Error/Alert Events
- **Event Type**: error
- **Description**: Errors, warnings, critical conditions
- **Frequency**: 42% of events
- **Key Fields**: host, severity, error_code, message
- **Detection Rule**: severity="critical" OR "error" OR "alert"
- **Example**: "Critical: link failure on interface"
```

#### netauth Event Types

```markdown
## Index: netauth

### Login Success
- **Event Type**: login_success
- **Description**: User successfully authenticated
- **Frequency**: 60% of events
- **Key Fields**: user, src_ip, method (AD/RADIUS/etc), mfa_status
- **Detection Rule**: status="success" OR result="success" AND event_type IN (login, authentication)
- **Example**: "user jsmith login success from 192.168.1.100"

### Login Failure
- **Event Type**: login_failure
- **Description**: Authentication failed
- **Frequency**: 20% of events
- **Key Fields**: user, src_ip, reason (wrong_password, account_locked, etc)
- **Detection Rule**: status="failure" OR result="failure" AND event_type IN (login, authentication)
- **Example**: "user admin login failed from 192.168.1.50"

### MFA Events
- **Event Type**: mfa_event
- **Description**: MFA challenge, success, or failure
- **Frequency**: 15% of events
- **Key Fields**: user, mfa_method, status, src_ip
- **Detection Rule**: "MFA" OR "multi-factor" OR "2fa" OR "totp"
- **Example**: "MFA challenge sent to jsmith"

### Password Change
- **Event Type**: password_change
- **Description**: User changed password
- **Frequency**: 2% of events
- **Key Fields**: user, timestamp
- **Detection Rule**: "password changed" OR "password reset"
- **Example**: "user jsmith password changed"

### Account Lockout
- **Event Type**: account_lockout
- **Description**: Account locked due to failed attempts
- **Frequency**: 2% of events
- **Key Fields**: user, reason, failed_attempts
- **Detection Rule**: "account locked" OR "account disabled"
- **Example**: "user guest account locked after 5 failed attempts"

### Administrative Actions
- **Event Type**: admin_action
- **Description**: Admin action on account (creation, deletion, reset)
- **Frequency**: 1% of events
- **Key Fields**: admin_user, target_user, action
- **Detection Rule**: "created" OR "deleted" OR "reset" AND event_type="admin"
- **Example**: "admin jsmith created new account guest"
```

#### osnix Event Types

```markdown
## Index: osnix

### Process Start/Stop
- **Event Type**: process_lifecycle
- **Description**: Process started or stopped
- **Frequency**: 35% of events
- **Key Fields**: host, process_name, process_id, user, exit_code
- **Detection Rule**: "started" OR "exited" OR "terminated"
- **Example**: "sshd[12345] started by user root"

### File Access
- **Event Type**: file_access
- **Description**: File read, write, or execute
- **Frequency**: 15% of events
- **Key Fields**: host, user, filename, action, permission
- **Detection Rule**: "file accessed" OR "permission denied" OR "open"
- **Example**: "user jsmith accessed /etc/passwd"

### Privilege Escalation
- **Event Type**: privilege_escalation
- **Description**: User escalated privileges (sudo, su)
- **Frequency**: 5% of events
- **Key Fields**: host, user, command, success
- **Detection Rule**: "sudo" OR "su " OR "privilege escalation"
- **Example**: "user jsmith executed sudo ls"

### Login Events
- **Event Type**: ssh_login
- **Description**: SSH or local login
- **Frequency**: 20% of events
- **Key Fields**: host, user, src_ip, status
- **Detection Rule**: "accepted\|from" OR "login" OR "ssh"
- **Example**: "Accepted publickey for jsmith from 192.168.1.100"

### Service Events
- **Event Type**: service_change
- **Description**: Service started, stopped, failed
- **Frequency**: 10% of events
- **Key Fields**: host, service_name, status
- **Detection Rule**: "service" AND ("started" OR "stopped" OR "failed")
- **Example**: "httpd service started"

### System Events
- **Event Type**: system_event
- **Description**: Boot, shutdown, reboot
- **Frequency**: 5% of events
- **Key Fields**: host, event
- **Detection Rule**: "boot" OR "shutdown" OR "reboot"
- **Example**: "system reboot initiated"

### Error Events
- **Event Type**: error
- **Description**: Errors, failures, warnings
- **Frequency**: 10% of events
- **Key Fields**: host, severity, error_code, message
- **Detection Rule**: "ERROR" OR "FAILED" OR "error"
- **Example**: "ERROR: Connection refused"
```

#### netfw Event Types

```markdown
## Index: netfw

### Traffic Allowed
- **Event Type**: traffic_allowed
- **Description**: Connection or traffic allowed
- **Frequency**: 50% of events
- **Key Fields**: src_ip, dest_ip, dest_port, protocol, bytes
- **Detection Rule**: action="allow" OR disposition="allow"
- **Example**: "connection from 192.168.1.100 to 10.0.0.50:443 allowed"

### Traffic Denied/Blocked
- **Event Type**: traffic_blocked
- **Description**: Connection or traffic denied
- **Frequency**: 40% of events
- **Key Fields**: src_ip, dest_ip, dest_port, protocol, reason
- **Detection Rule**: action="deny" OR action="drop" OR disposition="block"
- **Example**: "connection from 192.168.1.100 to 10.0.0.50:443 blocked"

### Policy Change
- **Event Type**: policy_change
- **Description**: Firewall policy modified
- **Frequency**: 1% of events
- **Key Fields**: admin, change_type, object
- **Detection Rule**: "policy" AND ("added" OR "changed" OR "deleted")
- **Example**: "admin modified firewall rule 100"

### Threat Detected
- **Event Type**: threat_detection
- **Description**: Malware, intrusion, or threat detected
- **Frequency**: 5% of events
- **Key Fields**: src_ip, threat_type, threat_name, severity
- **Detection Rule**: "threat" OR "malware" OR "intrusion" OR "attack"
- **Example**: "malware detected in traffic from 192.168.1.100"

### VPN Events
- **Event Type**: vpn_event
- **Description**: VPN connect, disconnect, auth
- **Frequency**: 3% of events
- **Key Fields**: user, src_ip, vpn_gateway, status
- **Detection Rule**: "VPN" OR "vpn" AND ("connected" OR "disconnected" OR "auth")
- **Example**: "user jsmith connected to VPN from 8.8.8.8"

### Application Control
- **Event Type**: app_control_event
- **Description**: Application blocked or allowed
- **Frequency**: 1% of events
- **Key Fields**: src_ip, application, action
- **Detection Rule**: "application" AND ("blocked" OR "allowed")
- **Example**: "YouTube blocked for user in department_sales"
```

### Step 3: Create Detection Rules (60 minutes)

For each event type, create a Splunk query that identifies those events:

```spl
# Example: Detect login_failure events in netauth
index=netauth (status="failure" OR result="failure")
  AND (event_type IN (login, authentication) OR source="*radius*" OR source="*ad*")
| stats count by user, src_ip, status
```

**Create a detection query for each event type and save them in `queries/event-typing/`:**

- `netops_link_state_change.spl`
- `netops_performance_metric.spl`
- `netauth_login_failure.spl`
- `netauth_mfa_event.spl`
- `osnix_privilege_escalation.spl`
- `netfw_traffic_blocked.spl`
- etc.

### Step 4: Test Detection Rules (30 minutes)

For each detection rule, run it and verify:
1. Do results make sense?
2. What's the count/frequency?
3. Are there false positives?
4. Do you capture all variants?

**Example testing query**:
```spl
index=netauth
| stats count by user, status, result
| where status="failure" OR result="failure"
```

Document any adjustments needed to your detection rules.

### Step 5: Document Event Type Catalog (45 minutes)

Create a document: `templates/event-type-catalog.md`

```markdown
# Event Type Catalog

## Overview
Total event types: 25
Distribution:
- netops: 5 types
- netauth: 6 types
- osnix: 7 types
- netfw: 6 types (but 1% are unclassified)

## netops Events

### Link State Change
**Event Type ID**: netops_001
**Status**: Confirmed
**Frequency**: ~5% of netops (25K/day)
**Detection Query**: `index=netops ("link up" OR "link down" OR "interface up" OR "interface down")`
**Key Fields**: host, interface, state, timestamp
**Field Mappings**:
- Interface name: interface, port, if_name
- State: state, status

### Performance Metrics
**Event Type ID**: netops_002
**Status**: Confirmed
**Frequency**: ~40% of netops (200K/day)
**Detection Query**: `index=netops ("CPU" OR "memory" OR "utilization" OR "bandwidth")`
**Key Fields**: host, metric_name, metric_value, threshold
**Field Mappings**:
- Metric: metric_name, metric, counter
- Value: metric_value, value

... (continue for all event types)
```

### Step 6: Identify Unclassified Events (30 minutes)

Some events may not fit into your categories. Find them:

```spl
index=netops
| NOT ("link" OR "CPU" OR "memory" OR "config" OR "BGP" OR "OSPF" OR severity="critical")
| head 100
| fields _raw
```

Questions about unclassified:
- Should they be classified? (add new event type?)
- Are they important? (or noise?)
- Should they be tagged as "other"?

Document any new event types you discover.

## Event Type Matrix

Create a matrix showing:

| Event Type | Index | Frequency | Key Field 1 | Key Field 2 | Key Field 3 |
|---|---|---|---|---|---|
| link_state_change | netops | 5% | host | interface | state |
| performance_metric | netops | 40% | host | metric_name | metric_value |
| login_success | netauth | 60% | user | src_ip | status |
| login_failure | netauth | 20% | user | src_ip | reason |
| privilege_escalation | osnix | 5% | host | user | command |
| traffic_allowed | netfw | 50% | src_ip | dest_ip | dest_port |
| traffic_blocked | netfw | 40% | src_ip | dest_ip | reason |

## Common Event Typing Patterns

### Security Events
Typically have:
- user (who?)
- action (what happened?)
- status (success/failure?)
- severity (how bad?)
- timestamp (when?)

### Network Events
Typically have:
- src_ip (where from?)
- dest_ip (where to?)
- port (which service?)
- action (allowed/blocked?)
- protocol (tcp/udp?)
- bytes (how much data?)

### System Events
Typically have:
- host (which server?)
- process_name (what process?)
- user (which user?)
- action (start/stop/error?)
- exit_code (success/failure?)

## Deliverables Checklist

By end of Phase 2b (Event Typing), you should have:

- [ ] Event type definitions for all 4 indexes
- [ ] Detection queries for each event type (tested)
- [ ] Event type catalog document
- [ ] Frequency/distribution analysis
- [ ] Handling plan for unclassified events
- [ ] Key fields documented for each event type
- [ ] Detection rules saved in queries folder

## Next Steps

Once you complete event typing:
1. ✅ You understand what events are in your data
2. ⏭️ Move to Phase 2c: [04-tagging-strategy.md](04-tagging-strategy.md)
3. In Phase 2c: Create tags to organize events

## Appendix: Event Type Template

```markdown
## Event Type: [name]

**Event Type ID**: [unique_id]
**Index**: [which index?]
**Frequency**: [% of index]
**Importance**: [critical/high/medium/low]

### Description
[What does this event mean? Why do we care?]

### Detection
```spl
[Splunk query to identify this event type]
```

### Key Fields
- [field1]: Description
- [field2]: Description
- [field3]: Description

### Field Mappings
| Concept | Field Names |
|---------|------------|
| [concept] | field1, field2, field3 |

### Example Events
```
[Sample raw event 1]
[Sample raw event 2]
```

### Related Event Types
- [event_type_1]
- [event_type_2]

### Notes
[Any special considerations?]
```

---

**Tip**: Your event types drive everything in phases 3 & 4. Take time to get them right!
