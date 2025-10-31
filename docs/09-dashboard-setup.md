# Phase 4d: Complete Monitoring & Dashboarding

**Phase**: 4 of 4 (Part 4 - Final)
**Duration**: Weeks 7-8 (final week)
**Time Commitment**: 5-7 hours
**Skill Level**: Intermediate

## Goal

Create a comprehensive dashboarding and monitoring system that gives visibility into:
- Overall data quality health
- Compliance status
- Data model performance
- Ongoing issues and trends
- User adoption and impact

## Why This Matters

Once you've built data models and quality checks, you need to:
- Make findings visible to stakeholders
- Track progress over time
- Spot trends early
- Show ROI of this work
- Drive action on issues

## Components of Complete Monitoring

### 1. Executive Dashboard
High-level metrics for leadership

### 2. Data Quality Dashboard
Detailed quality metrics and issues

### 3. Data Model Performance Dashboard
Search performance and usage

### 4. Compliance & Audit Dashboard
Compliance-relevant events and coverage

### 5. Operational Dashboard
Day-to-day monitoring for data team

## Dashboard 1: Executive Summary

```xml
<dashboard version="1.1">
  <label>Data Onboarding - Executive Summary</label>
  <description>Overall progress and health of data initiatives</description>

  <row>
    <panel>
      <title>Overall Project Status</title>
      <html>
        <div style="text-align: center; padding: 20px;">
          <h2>Splunk Data Onboarding Program</h2>
          <h3>Phase 4 - Quality & Monitoring</h3>
          <p style="font-size: 16px;">Week 8 of 8</p>
        </div>
      </html>
    </panel>
  </row>

  <row>
    <panel>
      <title>Data Quality Score</title>
      <single>
        <search>
          <query>
| multikv
| search (index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d
| eval quality_score=case(
    [quality scoring formula],
    1, 0
  )
| stats avg(quality_score) as avg_score
| eval score_pct=round(avg_score*100)
| fields score_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
          <refresh>1h</refresh>
        </search>
        <option name="underLabel">% Quality Score (Target: 95%)</option>
        <option name="useThousandSeparators">0</option>
      </single>
    </panel>

    <panel>
      <title>Event Count (7-day total)</title>
      <single>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d
| stats count
| eval count_millions=round(count/1000000, 1)
| fields count_millions
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="underLabel">Millions of Events</option>
      </single>
    </panel>

    <panel>
      <title>Data Freshness</title>
      <single>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops)
| stats max(_time) as latest
| eval delay_minutes=round((now()-latest)/60)
| fields delay_minutes
          </query>
          <earliest>-4h</earliest>
          <latest>now</latest>
          <refresh>5m</refresh>
        </search>
        <option name="underLabel">Minutes Delay (Target: <5)</option>
      </single>
    </panel>
  </row>

  <row>
    <panel>
      <title>Quality by Index</title>
      <table>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d | stats count as events, avg(quality_score) as quality | eval index="netfw"],
  [search index=netauth earliest=-7d | stats count as events, avg(quality_score) as quality | eval index="netauth"],
  [search index=osnix earliest=-7d | stats count as events, avg(quality_score) as quality | eval index="osnix"],
  [search index=netops earliest=-7d | stats count as events, avg(quality_score) as quality | eval index="netops"]
| eval quality_pct=round(quality*100),
       status=case(
         quality >= 0.95, "✓ Excellent",
         quality >= 0.85, "△ Good",
         quality >= 0.70, "! Acceptable",
         1, "✗ Poor"
       )
| table index, events, quality_pct, status
| rename index as Index, events as "Event Count", quality_pct as "Quality %", status as Status
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Critical Issues This Week</title>
      <table>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d | where overall_quality_score < 80 | eval severity="CRITICAL", issue="Quality degraded"],
  [search earliest=-7d | where misrouted_pct > 2 | eval severity="HIGH", issue="Misrouting detected"],
  [search earliest=-7d | where malformed_pct > 1 | eval severity="HIGH", issue="Malformed events"]
| stats count by severity, issue
| sort severity
| rename severity as Severity, issue as Issue, count as Count
| head 10
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>

    <panel>
      <title>Remediation Status</title>
      <table>
        <search>
          <query>
| inputlookup remediation_tracker.csv
| where date >= relative_time(now(), "-7d")
| stats count as tickets by status
| rename status as Status, tickets as Count
| eval priority_order=case(Status="Open", 1, Status="In Progress", 2, Status="Resolved", 3)
| sort priority_order
| fields - priority_order
          </query>
          <earliest>-30d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Program Progress</title>
      <html>
        <div style="padding: 20px; background: #f0f0f0; border-radius: 5px;">
          <h4>Phases Completed</h4>
          <ul>
            <li style="color: green;"><strong>✓ Phase 1:</strong> Discovery & Profiling - COMPLETE</li>
            <li style="color: green;"><strong>✓ Phase 2:</strong> Classification & Tagging - COMPLETE</li>
            <li style="color: green;"><strong>✓ Phase 3:</strong> Data Models - COMPLETE</li>
            <li style="color: green;"><strong>✓ Phase 4:</strong> Quality Framework - COMPLETE</li>
          </ul>

          <h4>Next Steps</h4>
          <ul>
            <li><strong>Week 9:</strong> User training on data models and dashboards</li>
            <li><strong>Week 10:</strong> Address priority issues (remediation)</li>
            <li><strong>Week 11:</strong> Performance tuning and optimization</li>
            <li><strong>Week 12:</strong> Handoff to operations team</li>
          </ul>

          <h4>Success Metrics Achieved</h4>
          <ul>
            <li><strong>Data Inventory:</strong> 4 indexes, 12 sources, ~200 fields documented</li>
            <li><strong>Classification:</strong> 25 event types defined</li>
            <li><strong>Tagging:</strong> 45 tags deployed, 85% coverage</li>
            <li><strong>Data Models:</strong> 4 accelerated models built</li>
            <li><strong>Quality Visibility:</strong> Real-time monitoring implemented</li>
          </ul>
        </div>
      </html>
    </panel>
  </row>
</dashboard>
```

## Dashboard 2: Data Quality Details

```xml
<dashboard version="1.1">
  <label>Data Quality Details</label>
  <description>Deep dive into data quality metrics and issues</description>

  <row>
    <panel>
      <title>Quality Dimensions (7-day avg)</title>
      <chart>
        <search>
          <query>
| union
  [search earliest=-7d | stats avg(completeness) as completeness | eval dimension="Completeness"],
  [search earliest=-7d | stats avg(correctness) as correctness | eval dimension="Correctness" | rename correctness as value],
  [search earliest=-7d | stats avg(consistency) as consistency | eval dimension="Consistency" | rename consistency as value],
  [search earliest=-7d | stats avg(timeliness) as timeliness | eval dimension="Timeliness" | rename timeliness as value],
  [search earliest=-7d | stats avg(uniqueness) as uniqueness | eval dimension="Uniqueness" | rename uniqueness as value]
| eval value=round(value*100)
| table dimension, value
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
        <option name="charting.axisTitleX.text">Quality Dimension</option>
        <option name="charting.axisTitleY.text">Score %</option>
      </chart>
    </panel>
  </row>

  <row>
    <panel>
      <title>Completeness by Field</title>
      <table>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d
| stats count(eval(isnotnull(src_ip))) as src_ip_present,
         count(eval(isnotnull(dest_ip))) as dest_ip_present,
         count(eval(isnotnull(user))) as user_present,
         count(eval(isnotnull(host))) as host_present,
         count as total by index
| eval src_ip_pct=round(src_ip_present/total*100, 2),
       dest_ip_pct=round(dest_ip_present/total*100, 2),
       user_pct=round(user_present/total*100, 2),
       host_pct=round(host_present/total*100, 2)
| table index, total, src_ip_pct, dest_ip_pct, user_pct, host_pct
| rename index as Index, total as "Total Events", src_ip_pct as "src_ip %",
         dest_ip_pct as "dest_ip %", user_pct as "user %", host_pct as "host %"
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Correctness - Field Format Validity</title>
      <chart>
        <search>
          <query>
index=netfw earliest=-7d
| stats count as total,
  count(eval(match(src_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"))) as src_ip_valid,
  count(eval(match(dest_ip, "^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"))) as dest_ip_valid,
  count(eval(action IN ("allow", "deny", "drop"))) as action_valid
| eval src_ip_pct=round(src_ip_valid/total*100),
       dest_ip_pct=round(dest_ip_valid/total*100),
       action_pct=round(action_valid/total*100)
| eval src_ip_status=if(src_ip_pct >= 99, "PASS", "FAIL"),
       dest_ip_status=if(dest_ip_pct >= 99, "PASS", "FAIL"),
       action_status=if(action_pct >= 99.5, "PASS", "FAIL")
| table src_ip_pct, dest_ip_pct, action_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">bar</option>
      </chart>
    </panel>

    <panel>
      <title>Quality Issues Log</title>
      <table>
        <search>
          <query>
| inputlookup quality_issues.csv
| where date >= relative_time(now(), "-7d")
| eval date_nice=strftime(date, "%m/%d %H:%M")
| table date_nice, index, issue_type, severity, count, status
| rename date_nice as "Date", index as Index, issue_type as "Issue Type",
         severity as Severity, count as Count, status as Status
| sort - date_nice
| head 20
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Dashboard 3: Data Model Performance

```xml
<dashboard version="1.1">
  <label>Data Model Performance & Adoption</label>
  <description>Monitor data model acceleration and usage</description>

  <row>
    <panel>
      <title>Data Model Search Performance</title>
      <table>
        <search>
          <query>
| rest /services/datamodel/model
| search name IN (netfw_model, netauth_model, osnix_model, netops_model)
| table name, latest_time, acceleration.enabled, acceleration.status
| rename name as "Data Model", latest_time as "Last Updated",
         acceleration.enabled as "Acceleration", acceleration.status as "Status"
          </query>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Search Time Comparison (with vs without DM)</title>
      <chart>
        <search>
          <query>
| union
  [search index=netfw earliest=-7d src_ip=192.* | stats count | eval method="Traditional SPL"],
  [search | datamodel netfw_model Traffic_Events | search is_internal_source=1 | stats count | eval method="Data Model"]
| timechart avg(count) by method
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">column</option>
      </chart>
    </panel>

    <panel>
      <title>Data Model Acceleration Status</title>
      <html>
        <div style="padding: 15px;">
          <h4>Acceleration Summary</h4>
          <table style="width: 100%; border-collapse: collapse;">
            <tr style="background: #f5f5f5;">
              <th style="padding: 8px; border: 1px solid #ddd;">Model</th>
              <th style="padding: 8px; border: 1px solid #ddd;">Acceleration</th>
              <th style="padding: 8px; border: 1px solid #ddd;">Status</th>
              <th style="padding: 8px; border: 1px solid #ddd;">Disk Usage</th>
            </tr>
            <tr>
              <td style="padding: 8px; border: 1px solid #ddd;">netfw_model</td>
              <td style="padding: 8px; border: 1px solid #ddd;">Enabled</td>
              <td style="padding: 8px; border: 1px solid #ddd; background: #90EE90;">✓ Accelerating</td>
              <td style="padding: 8px; border: 1px solid #ddd;">2.5GB</td>
            </tr>
            <tr>
              <td style="padding: 8px; border: 1px solid #ddd;">netauth_model</td>
              <td style="padding: 8px; border: 1px solid #ddd;">Enabled</td>
              <td style="padding: 8px; border: 1px solid #ddd; background: #90EE90;">✓ Accelerating</td>
              <td style="padding: 8px; border: 1px solid #ddd;">800MB</td>
            </tr>
            <tr>
              <td style="padding: 8px; border: 1px solid #ddd;">osnix_model</td>
              <td style="padding: 8px; border: 1px solid #ddd;">Enabled</td>
              <td style="padding: 8px; border: 1px solid #ddd; background: #90EE90;">✓ Accelerating</td>
              <td style="padding: 8px; border: 1px solid #ddd;">3.2GB</td>
            </tr>
            <tr>
              <td style="padding: 8px; border: 1px solid #ddd;">netops_model</td>
              <td style="padding: 8px; border: 1px solid #ddd;">Enabled</td>
              <td style="padding: 8px; border: 1px solid #ddd; background: #90EE90;">✓ Accelerating</td>
              <td style="padding: 8px; border: 1px solid #ddd;">600MB</td>
            </tr>
          </table>
          <p style="margin-top: 10px; font-size: 12px; color: #666;">
            Total acceleration disk: 7.1GB (acceptable for 7.5M events/day)
          </p>
        </div>
      </html>
    </panel>
  </row>
</dashboard>
```

## Dashboard 4: Compliance & Audit

```xml
<dashboard version="1.1">
  <label>Compliance & Audit Coverage</label>
  <description>Track compliance-relevant events and audit trail</description>

  <row>
    <panel>
      <title>Audit-Required Events Coverage</title>
      <single>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d tag=audit_required
| stats count as audit_events
| append [
  search (index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d
  | stats count as total_events
]
| stats first(audit_events) as audit_count, first(total_events) as total_count
| eval audit_pct=round(audit_count/total_count*100, 2)
| fields audit_pct
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="underLabel">% Audit-Tagged Events (Target: 100%)</option>
      </single>
    </panel>

    <panel>
      <title>PCI Compliance Events</title>
      <single>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d tag=pci
| stats count
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="underLabel">Events Tagged for PCI (7-day)</option>
      </single>
    </panel>

    <panel>
      <title>HIPAA Compliance Events</title>
      <single>
        <search>
          <query>
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-7d tag=hipaa
| stats count
          </query>
          <earliest>-7d</earliest>
          <latest>now</latest>
        </search>
        <option name="underLabel">Events Tagged for HIPAA (7-day)</option>
      </single>
    </panel>
  </row>

  <row>
    <panel>
      <title>Authentication Audit Trail</title>
      <table>
        <search>
          <query>
index=netauth tag=audit_required earliest=-24h
| stats count by user, status, _time
| eval time_nice=strftime(_time, "%m/%d %H:%M")
| table user, status, count, time_nice
| rename user as User, status as Status, count as "Event Count", time_nice as Time
| sort - time_nice
| head 50
          </query>
          <earliest>-24h</earliest>
          <latest>now</latest>
          <refresh>10m</refresh>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Dashboard 5: Operations Dashboard

```xml
<dashboard version="1.1">
  <label>Operational Monitoring</label>
  <description>Day-to-day monitoring for data team</description>

  <row>
    <panel>
      <title>Active Alerts</title>
      <single>
        <search>
          <query>
| rest /services/alerts/alert_status
| search alert_type=scheduled
| stats count
          </query>
        </search>
        <option name="underLabel">Active Alerts</option>
      </single>
    </panel>

    <panel>
      <title>Recent Alert Triggers (Last 24h)</title>
      <table>
        <search>
          <query>
index=_internal group=default earliest=-24h alert_actions=*
| stats count by alert_name, alert_type
| sort - count
| rename alert_name as "Alert", alert_type as Type, count as Triggered
| head 10
          </query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Index Growth (7 Days)</title>
      <chart>
        <search>
          <query>
| rest /services/data/indexes status=active
| search title IN (netfw, netauth, osnix, netops, main, ib_dns_capture, ib_syslog)
| table title, current_size_mb
| timechart sum(current_size_mb) by title
          </query>
        </search>
        <option name="charting.chart">column</option>
      </chart>
    </panel>

    <panel>
      <title>Data Ingestion Status</title>
      <table>
        <search>
          <query>
| rest /services/data/inputs
| search disabled=0
| stats count by index
| append [
  search (index=netfw OR index=netauth OR index=osnix OR index=netops)
  | timechart count span=1h
  | stats latest as current_rate
  | eval index="Current Rate (events/hour)"
]
| rename index as Index, count as "Input Count"
          </query>
        </search>
      </table>
    </panel>
  </row>

  <row>
    <panel>
      <title>Open Remediation Items</title>
      <table>
        <search>
          <query>
| inputlookup remediation_tracker.csv
| search status="Open" OR status="In Progress"
| fields issue_id, issue_description, index, severity, assigned_to, due_date
| rename issue_id as ID, issue_description as Description, index as Index,
         severity as Severity, assigned_to as "Assigned To", due_date as "Due Date"
| sort severity
          </query>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Step 2: Create CSV Lookup Tables

Create supporting CSV files for dashboard data:

### File: `templates/remediation-tracker.csv`

```csv
issue_id,date,index,issue_type,severity,description,assigned_to,status,due_date,notes
REM-001,2025-10-31,netfw,misrouting,HIGH,5K auth events in netfw,John Smith,Open,2025-11-07,Contact VPN team
REM-002,2025-10-31,osnix,malformed,HIGH,175K events with bad formatting,Jane Doe,In Progress,2025-11-03,Need to identify source
REM-003,2025-10-28,netauth,field_extraction,MEDIUM,3% missing user field,Bob Johnson,Resolved,2025-10-31,Fixed RADIUS parsing
REM-004,2025-10-25,netops,completeness,MEDIUM,15% missing host field,Alice Brown,Resolved,2025-10-28,Updated syslog extraction
```

### File: `templates/quality-issues.csv`

```csv
date,index,issue_type,severity,count,status,details
2025-10-31 14:30,netfw,completeness,HIGH,5000,Open,Missing src_ip field
2025-10-31 12:15,netauth,correctness,MEDIUM,250,Open,Invalid user format
2025-10-30 18:45,osnix,malformed,HIGH,2500,Investigating,Encoding issues detected
2025-10-29 09:30,netops,timeliness,MEDIUM,0,Resolved,Data delay resolved
```

## Step 3: Create Alert Configuration

Define alerts for critical situations:

```spl
# Alert 1: Quality Score Drop
(index=netfw OR index=netauth OR index=osnix OR index=netops) earliest=-1d
| stats avg(quality_score) as current_quality
| appendcols [
  search earliest=-8d@d latest=-1d@d (index=netfw OR index=netauth OR index=osnix OR index=netops)
  | stats avg(quality_score) as baseline_quality
]
| eval quality_drop=baseline_quality-current_quality
| where quality_drop > 0.10
| eval alert_message="ALERT: Quality dropped by " + round(quality_drop*100) + "% (from " +
       round(baseline_quality*100) + "% to " + round(current_quality*100) + "%)"
```

**Alert Actions**:
- Email to data@company.com
- Slack: #data-quality-alerts
- Create ticket in JIRA

## Step 4: Create Documentation & Runbook

Create a guide for using these dashboards:

```markdown
# Dashboard User Guide

## For Executives (Weekly Check-in)

1. Open **Executive Summary** dashboard
2. Check overall quality score (target: 95%+)
3. Review critical issues
4. Assess remediation progress

**Questions to answer**:
- Is data quality improving or degrading?
- Are we on track with remediation?
- Any blockers or escalations needed?

## For Data Team (Daily Operations)

1. Open **Operational Monitoring** dashboard
2. Check for active alerts
3. Review open remediation items
4. Check index ingestion status

**Daily tasks**:
- Respond to alerts within 30 minutes
- Update remediation tracker
- Monitor quality metrics
- Escalate critical issues

## For Compliance/Audit

1. Open **Compliance & Audit Coverage** dashboard
2. Verify audit-required events are tagged
3. Check PCI/HIPAA event counts
4. Export audit trail for reports

**Monthly**:
- Generate compliance report
- Validate event coverage
- Document any gaps
```

## Deliverables Checklist

By end of Phase 4d (Complete Monitoring), you should have:

- [ ] Executive Summary dashboard created
- [ ] Data Quality Details dashboard created
- [ ] Data Model Performance dashboard created
- [ ] Compliance & Audit dashboard created
- [ ] Operational Monitoring dashboard created
- [ ] Alert rules configured (3+ key alerts)
- [ ] Lookup CSV files created
- [ ] Dashboard user guide documented
- [ ] Alert recipients configured

## Post-Implementation (Weeks 9-12)

### Week 9: Training & Adoption
- Train analysts on using data models
- Demonstrate dashboard value
- Gather feedback

### Week 10: Remediation Focus
- Address critical issues identified
- Improve quality scores
- Document resolutions

### Week 11: Optimization
- Tune acceleration windows
- Optimize expensive searches
- Refine quality thresholds

### Week 12: Handoff
- Transfer ownership to operations
- Complete documentation
- Establish SLAs
- Schedule quarterly reviews

## Success Metrics (End Goal)

✅ **Data Quality**: 95%+ overall score
✅ **Completeness**: 99% of critical fields present
✅ **Correctness**: 99% of fields in valid format
✅ **Timeliness**: Data arriving within 5 minutes
✅ **Tag Coverage**: 95%+ of events tagged
✅ **Data Models**: 4 accelerated models with 100+ daily users
✅ **Misrouting**: < 1% of events in wrong index
✅ **Malformed**: < 0.5% of events malformed
✅ **Adoption**: 80%+ of analysts using data models
✅ **Remediation**: All critical issues resolved

## Conclusion

By completing all 4 phases (8 weeks):
1. ✅ You understand your data completely
2. ✅ Data is classified and tagged consistently
3. ✅ Analysts can search efficiently with data models
4. ✅ Quality is visible and actionable
5. ✅ Issues are identified and tracked
6. ✅ Team has tools and processes to maintain quality

You've transformed from "blank sheet" to a professionally managed data environment!

---

**Next Steps**:
- Schedule kickoff meeting
- Form core team (2-3 people)
- Allocate time: 50-60 hours over 8 weeks
- Begin Phase 1: Index Profiling

**Questions?** Reference the guides or consult your team.
