# Splunk Index Reference

**Complete list of indexes covered by this framework:**

## Primary Indexes (7 total)

| Index | Purpose | Data Type | Typical Sources | Event Volume |
|---|---|---|---|---|
| **netfw** | Network Firewall | Network traffic logs, threats | Palo Alto, Fortinet, Check Point | High (2-5M/day) |
| **netops** | Network Operations | Device metrics, link states, config | Routers, switches, load balancers | Medium (500K-2M/day) |
| **osnix** | Operating System / Unix | System events, processes, logins | Linux, Unix syslog, application logs | Very High (3-10M/day) |
| **netauth** | Network Authentication | Login events, MFA, credentials | Active Directory, RADIUS, VPN | High (1-5M/day) |
| **main** | Default/Miscellaneous | General logs, default index | Any sources not routed elsewhere | Variable |
| **ib_dns_capture** | DNS Records | DNS queries and responses | DNS servers, network probes | Very High (5-20M/day) |
| **ib_syslog** | Syslog Collection | Generic syslog events | Syslog collectors, forwarded events | High (1-10M/day) |

## Index Descriptions

### netfw (Network Firewall)
- **Primary Use**: Security and network traffic analysis
- **Key Fields**: src_ip, dest_ip, dest_port, protocol, action (allow/deny), bytes, threat_name
- **Event Types**: traffic_allowed, traffic_blocked, threat_detected, vpn_event, policy_change
- **Expected Volume**: 2.5M events/day (adjust based on your environment)
- **Quality Focus**: Routing accuracy, field completeness, threat classification

### netops (Network Operations)
- **Primary Use**: Infrastructure and network device monitoring
- **Key Fields**: host, metric_name, metric_value, severity, interface, status
- **Event Types**: link_change, performance_metric, config_change, routing_event, error
- **Expected Volume**: 500K-2M events/day (depends on syslog volume)
- **Quality Focus**: Device identification, metric extraction, timestamp consistency

### osnix (Operating System / Unix)
- **Primary Use**: System administration and process monitoring
- **Key Fields**: host, user, process_name, exit_code, severity, command
- **Event Types**: process_lifecycle, user_access, privilege_escalation, service_change, system_event
- **Expected Volume**: 3-10M events/day (varies by syslog load)
- **Quality Focus**: Host identification, user tracking, process execution patterns

### netauth (Network Authentication)
- **Primary Use**: Identity and access management, compliance
- **Key Fields**: user, status, src_ip, auth_method, mfa_status, timestamp
- **Event Types**: login_success, login_failure, mfa_event, password_change, account_lockout
- **Expected Volume**: 1-5M events/day
- **Quality Focus**: User field completeness, status consistency, audit requirements

### main (Default Index)
- **Primary Use**: Catch-all for unclassified data
- **Key Fields**: Varies (depends on what lands here)
- **Event Types**: Miscellaneous
- **Expected Volume**: Variable (should minimize through routing)
- **Quality Focus**: Identify and reroute events to proper indexes

### ib_dns_capture (DNS Records)
- **Primary Use**: DNS query logging and analytics
- **Key Fields**: query_name, record_type, src_ip, response_code, response_time
- **Event Types**: dns_query, dns_response, dns_error
- **Expected Volume**: 5-20M events/day (DNS is high volume)
- **Quality Focus**: Query completeness, response code accuracy, performance metrics

### ib_syslog (Syslog Collection)
- **Primary Use**: Generic syslog aggregation (central collection point)
- **Key Fields**: host, severity, source, message
- **Event Types**: Varies (depends on sources)
- **Expected Volume**: 1-10M events/day
- **Quality Focus**: Source identification, severity consistency, routing to specific indexes

## Index Selection Guide

**Choose the right index for your analysis:**

- **Network Security**: Use `netfw` (firewall traffic, threats)
- **Device Monitoring**: Use `netops` (interfaces, metrics, config)
- **System Administration**: Use `osnix` (processes, logins, services)
- **Authentication/Compliance**: Use `netauth` (logins, MFA, access)
- **DNS Analysis**: Use `ib_dns_capture` (queries, responses)
- **Generic Syslog**: Use `ib_syslog` (aggregation point) or route to specific indexes
- **Unclassified**: Use `main` (default) - plan to reroute

## Data Quality Expectations by Index

### netfw
- **Completeness**: src_ip, dest_ip, action required (99%+)
- **Correctness**: Valid IP format, valid action values (99%+)
- **Timeliness**: < 5 minutes delay
- **Uniqueness**: < 1% duplicates

### netops
- **Completeness**: host, severity optional (98%+)
- **Correctness**: Valid metric values (98%+)
- **Timeliness**: < 10 minutes delay (may be batch)
- **Uniqueness**: < 2% duplicates

### osnix
- **Completeness**: host required (99%+)
- **Correctness**: Valid exit codes, user names (98%+)
- **Timeliness**: < 5 minutes delay
- **Uniqueness**: < 2% duplicates

### netauth
- **Completeness**: user, status required (99%+)
- **Correctness**: Valid status values, user format (99%+)
- **Timeliness**: < 2 minutes delay (authentication is time-sensitive)
- **Uniqueness**: < 0.5% duplicates (auth should be unique)

### ib_dns_capture
- **Completeness**: query_name required (99%+)
- **Correctness**: Valid DNS formats (98%+)
- **Timeliness**: < 1 minute delay (DNS is real-time)
- **Uniqueness**: < 5% duplicates (DNS can be repetitive)

### ib_syslog
- **Completeness**: host, severity (90%+)
- **Correctness**: Valid severity values (95%+)
- **Timeliness**: < 10 minutes delay (aggregation point)
- **Uniqueness**: < 5% duplicates (depends on sources)

### main
- **Goal**: Minimize usage
- **Action**: Identify and reroute unclassified events to appropriate index

## Using This Reference

**In the guides**, when you see index names mentioned:
- Replace `netfw, netauth, osnix, netops` with `netfw, netauth, osnix, netops, main, ib_dns_capture, ib_syslog`
- Add similar analysis sections for `main`, `ib_dns_capture`, and `ib_syslog` as needed
- Follow the patterns in the guides but adapt for your specific data

**In queries**, you can:
- Run profiling against all 7 indexes: `index=netfw OR index=netauth OR index=osnix OR index=netops OR index=main OR index=ib_dns_capture OR index=ib_syslog`
- Focus on primary indexes first, extend to `main`, DNS, and syslog as needed
- Create separate analysis for high-volume indexes (osnix, ib_dns_capture)

## Implementation Priority

**Phase 1 (Profiling)**: All 7 indexes
**Phase 2 (Classification)**:
- Priority 1: netfw, netauth, osnix, netops (core indexes)
- Priority 2: ib_dns_capture, ib_syslog (secondary)
- Priority 3: main (catch-all, reroute when possible)

**Phase 3 (Data Models)**:
- Priority 1: netfw, netauth, osnix, netops
- Priority 2: ib_dns_capture (high volume)
- Optional: main, ib_syslog (accelerate after core)

**Phase 4 (Quality)**:
- All 7 indexes with monitoring
- Special focus on main (reduce volume by rerouting)

---

**Note**: This framework originally focused on 4 primary indexes. This reference extends it to cover all 7 indexes in your environment.
