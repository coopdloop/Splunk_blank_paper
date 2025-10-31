# Splunk Data Onboarding - Complete Checklist

Use this checklist to track your progress through all 4 phases.

---

## Phase 1: Discovery & Profiling (Weeks 1-2)

**Goal**: Understand what data you have in each index

- [ ] **Week 1 - Day 1-2: Initial Data Assessment**
  - [ ] Run query: Count events by index
  - [ ] Verify all 4 indexes have data
  - [ ] Check data freshness
  - [ ] Document initial findings
  - [ ] Schedule team kickoff meeting

- [ ] **Week 1 - Day 3-5: Detailed Profiling**
  - [ ] Run daily volume queries for each index
  - [ ] Identify top 10 sources per index
  - [ ] Identify top 10 sourcetypes per index
  - [ ] Create source/sourcetype inventory
  - [ ] Document findings in spreadsheet

- [ ] **Week 2 - Day 1-2: Field & Format Analysis**
  - [ ] Run fieldsummary for each index
  - [ ] Count total fields per index
  - [ ] Identify high-cardinality fields
  - [ ] Sample 10 raw events per index
  - [ ] Document format/parsing observations

- [ ] **Week 2 - Day 3-5: Synthesis**
  - [ ] Create profiling report (1-2 pages per index)
  - [ ] Document data freshness metrics
  - [ ] Note any data quality observations
  - [ ] Prepare findings for team review
  - [ ] Schedule Phase 2 kickoff

**Phase 1 Outputs**:
- [ ] Data profiling report (4 indexes documented)
- [ ] Source/sourcetype inventory
- [ ] Field catalog with cardinality analysis
- [ ] Data freshness confirmation
- [ ] Notes on format/parsing issues discovered

**Success Criteria**:
- [ ] All 4 indexes profiled
- [ ] Volume and freshness documented
- [ ] 95%+ of data analyzed
- [ ] Team alignment on findings

---

## Phase 2: Classification & Tagging (Weeks 3-4)

**Goal**: Classify events and create consistent organization

### Phase 2a: Field Discovery (Weeks 3)

- [ ] **Week 3 - Day 1-2: Field Analysis**
  - [ ] Extract complete field list from Phase 1
  - [ ] For each index:
    - [ ] Count total unique fields
    - [ ] Document field type (IP, enum, string, int)
    - [ ] Document field frequency (% of events)
  - [ ] Create field mapping matrix
  - [ ] Identify field naming inconsistencies

- [ ] **Week 3 - Day 3-5: Standardization**
  - [ ] For each "concept", identify all field names
    - [ ] IP addresses: src_ip, source_ip, srcip, sender, etc.
    - [ ] Hostnames: host, hostname, computer_name, etc.
    - [ ] Users: user, username, account_name, etc.
    - [ ] Actions: action, status, result, disposition, etc.
  - [ ] Choose standard name for each concept
  - [ ] Create field-mapping.csv
  - [ ] Document field types and formats
  - [ ] Identify critical vs optional fields

**Phase 2a Outputs**:
- [ ] Field catalog with statistics
- [ ] Field mapping CSV (current → standard)
- [ ] Critical fields list per index
- [ ] Data type documentation

### Phase 2b: Event Typing (Weeks 3-4)

- [ ] **Week 3-4 - Day 1-2: Event Classification**
  - [ ] For each index, sample 100+ events
  - [ ] Identify distinct event types
  - [ ] Group similar events together
  - [ ] Document 5-7 event types per index
  - [ ] Create detection queries for each type

- [ ] **Week 3-4 - Day 3-5: Event Documentation**
  - [ ] For each event type:
    - [ ] Create event-type-template.md entry
    - [ ] Document description & importance
    - [ ] List key fields
    - [ ] Provide sample events
    - [ ] Create detection query
    - [ ] Test detection query
  - [ ] Create event type catalog
  - [ ] Document frequency of each type
  - [ ] Note any unclassified events

**Phase 2b Outputs**:
- [ ] Event type catalog (25+ types across 4 indexes)
- [ ] Detection queries for each type
- [ ] Field requirements per event type
- [ ] Sample events documented

### Phase 2c: Tagging Strategy (Weeks 3-4, concurrent)

- [ ] **Week 3-4 - Tag Taxonomy Design**
  - [ ] Review pre-built taxonomy in templates/
  - [ ] Customize for your environment
  - [ ] Create 7 tag categories:
    - [ ] Domain (network, security, identity, infra, application)
    - [ ] Source (firewall, endpoint, cloud, etc.)
    - [ ] Action (allowed, blocked, success, failure, change)
    - [ ] Risk (critical, high, medium, low)
    - [ ] Compliance (pci, hipaa, sox, gdpr)
    - [ ] Technical (internal, external, malformed)
    - [ ] Category (authentication, traffic, config, malware, etc.)
  - [ ] Define 40-50 total tags
  - [ ] Document tag meanings & use cases
  - [ ] Create tag-taxonomy.csv

- [ ] **Week 3-4 - Tagging Rules**
  - [ ] For each event type, assign tags:
    - [ ] Pick exactly ONE domain tag
    - [ ] Pick applicable source tags
    - [ ] Pick ONE action tag (if applicable)
    - [ ] Pick ONE risk tag
    - [ ] Pick compliance tags (if applicable)
    - [ ] Pick technical tags (if applicable)
  - [ ] Create tagging rules in Splunk
  - [ ] Test tagging on sample events
  - [ ] Document tag coverage %

**Phase 2c Outputs**:
- [ ] Tag taxonomy CSV (45+ tags)
- [ ] Tagging rules (15+ rules)
- [ ] Tag coverage analysis
- [ ] Tag reference guide

**Phase 2 Success Criteria**:
- [ ] All indexes classified into 20-30 event types
- [ ] Field mapping completed (current → standard)
- [ ] 45+ tags created and documented
- [ ] Tagging rules created and tested
- [ ] 80%+ tag coverage achieved
- [ ] Team trained on classification

---

## Phase 3: Data Modeling (Weeks 5-6)

**Goal**: Build accelerated data models for fast searching

- [ ] **Week 5 - Day 1-2: Data Model Planning**
  - [ ] For each index, plan data model structure:
    - [ ] netfw: Define 4-5 objects (Traffic, Threat, VPN, Policy)
    - [ ] netauth: Define 4-5 objects (Authentication, MFA, Account, Privilege)
    - [ ] osnix: Define 5 objects (Process, User Access, Privilege, Service, System)
    - [ ] netops: Define 5 objects (Link, Performance, Config, Routing, Error)
  - [ ] For each object, list:
    - [ ] Base search (which events to include?)
    - [ ] Required fields
    - [ ] Optional fields
    - [ ] Calculated fields

- [ ] **Week 5 - Day 3-5: Data Model Creation**
  - [ ] Create .conf files for each index:
    - [ ] data-models/netfw-datamodel.conf
    - [ ] data-models/netauth-datamodel.conf
    - [ ] data-models/osnix-datamodel.conf
    - [ ] data-models/netops-datamodel.conf
  - [ ] In Splunk UI, create each data model:
    - [ ] Settings → Data Models
    - [ ] Add each object from .conf
    - [ ] Add calculated fields
    - [ ] Test object search

- [ ] **Week 6 - Day 1-2: Enable Acceleration**
  - [ ] For each data model object:
    - [ ] Click ⚙ (settings)
    - [ ] Check "Accelerate"
    - [ ] Set acceleration window (7d-30d)
    - [ ] Click Save
  - [ ] Monitor acceleration progress
  - [ ] Wait for acceleration to build (24-48 hours typical)
  - [ ] Document acceleration status

- [ ] **Week 6 - Day 3-5: Testing & Documentation**
  - [ ] Test each data model:
    - [ ] Run queries against each object
    - [ ] Verify results correct
    - [ ] Check search speed (< 5 seconds?)
    - [ ] Verify calculated fields working
  - [ ] Create data model dashboard
  - [ ] Document performance metrics
  - [ ] Create user guide

**Phase 3 Outputs**:
- [ ] 4 Data model configuration files
- [ ] 4 Accelerated data models in Splunk
- [ ] 15-20 calculated fields
- [ ] Data model dashboard
- [ ] Performance metrics documented

**Phase 3 Success Criteria**:
- [ ] All 4 data models created
- [ ] Acceleration enabled and building
- [ ] Searches complete in < 5 seconds
- [ ] Calculated fields working
- [ ] Team trained on using data models

---

## Phase 4: Quality & Monitoring (Weeks 7-8)

**Goal**: Detect quality issues and build remediation framework

### Phase 4a: Quality Checks (Week 7)

- [ ] **Week 7 - Day 1-2: Define Quality Thresholds**
  - [ ] Create templates/quality-thresholds.yaml with:
    - [ ] Completeness thresholds (% of critical fields)
    - [ ] Correctness thresholds (% in valid format)
    - [ ] Consistency targets (field name standardization)
    - [ ] Timeliness targets (max delay, volume variance)
    - [ ] Uniqueness targets (max duplicate %)
    - [ ] Misrouting threshold (% in wrong index)
  - [ ] Define for each index
  - [ ] Set realistic but aspirational targets

- [ ] **Week 7 - Day 3-5: Create Quality Queries**
  - [ ] Build completeness queries:
    - [ ] netfw_completeness.spl
    - [ ] netauth_completeness.spl
    - [ ] osnix_completeness.spl
    - [ ] netops_completeness.spl
  - [ ] Build correctness queries (IP validation, enum validation)
  - [ ] Build consistency queries (field name variance)
  - [ ] Build timeliness queries (data freshness, volume)
  - [ ] Build uniqueness queries (deduplication)
  - [ ] Test all queries with sample data

**Phase 4a Outputs**:
- [ ] Quality thresholds defined
- [ ] 20+ quality check queries created
- [ ] Quality scoring formula documented

### Phase 4b: Misrouted Detection (Week 7)

- [ ] **Week 7 - Create Misrouting Detection**
  - [ ] Define index signatures (what SHOULD be in each index)
  - [ ] Create detection queries for each index:
    - [ ] netfw_misrouting.spl - Find auth/process events
    - [ ] netauth_misrouting.spl - Find traffic/process events
    - [ ] osnix_misrouting.spl - Find firewall/auth events
    - [ ] netops_misrouting.spl - Find firewall/auth events
  - [ ] Quantify misrouting % per index
  - [ ] Create misrouting dashboard
  - [ ] Document root causes
  - [ ] Create remediation plan

**Phase 4b Outputs**:
- [ ] Misrouting detection queries
- [ ] Root cause analysis
- [ ] Remediation playbook
- [ ] Misrouting dashboard

### Phase 4c: Malformed Detection (Week 7)

- [ ] **Week 7 - Create Malformation Detection**
  - [ ] Create templates/field-validation-rules.yaml:
    - [ ] Field format expectations (IP pattern, enum values, ranges)
    - [ ] For critical fields in each index
  - [ ] Create detection queries:
    - [ ] Missing fields detection
    - [ ] Invalid format detection
    - [ ] Out-of-range detection
    - [ ] Encoding issues detection
    - [ ] Truncation detection
  - [ ] Quantify malformation %
  - [ ] Create malformed events dashboard
  - [ ] Document common issues

**Phase 4c Outputs**:
- [ ] Field validation rules
- [ ] Malformation detection queries
- [ ] Malformed events dashboard
- [ ] Issue remediation procedures

### Phase 4d: Monitoring Dashboards (Week 8)

- [ ] **Week 8 - Day 1-2: Build Dashboards**
  - [ ] Executive Summary Dashboard:
    - [ ] Overall quality score
    - [ ] Event counts
    - [ ] Critical issues list
    - [ ] Remediation status
  - [ ] Data Quality Details Dashboard:
    - [ ] Quality by dimension (completeness, correctness, etc.)
    - [ ] Completeness by field
    - [ ] Issues log
  - [ ] Data Model Performance Dashboard:
    - [ ] Acceleration status
    - [ ] Search time comparison
    - [ ] Data model usage
  - [ ] Compliance & Audit Dashboard:
    - [ ] Audit-required events %
    - [ ] PCI/HIPAA event counts
    - [ ] Compliance coverage
  - [ ] Operations Dashboard:
    - [ ] Active alerts
    - [ ] Recent alert triggers
    - [ ] Open remediation items

- [ ] **Week 8 - Day 3-5: Configure Monitoring**
  - [ ] Create alerting rules (3+ key alerts)
  - [ ] Configure alert actions (email, Slack, tickets)
  - [ ] Create lookup CSVs:
    - [ ] remediation-tracker.csv
    - [ ] quality-issues.csv
  - [ ] Set up recurring quality reports
  - [ ] Create dashboard user guide
  - [ ] Train team on monitoring

**Phase 4d Outputs**:
- [ ] 5+ comprehensive dashboards
- [ ] Alert rules configured (3+ alerts)
- [ ] Lookup CSV files
- [ ] Dashboard user guide
- [ ] Monitoring procedures documented

**Phase 4 Success Criteria**:
- [ ] Quality visible in dashboards
- [ ] Misrouting detected and tracked
- [ ] Malformed events identified
- [ ] Alerts configured
- [ ] Remediation plan created
- [ ] Team trained on monitoring

---

## Post-Implementation (Weeks 9-12)

- [ ] **Week 9: Training & Adoption**
  - [ ] Train analysts on data models
  - [ ] Demo dashboards to team
  - [ ] Gather feedback
  - [ ] Address questions

- [ ] **Week 10: Remediation**
  - [ ] Address critical issues
  - [ ] Improve quality scores (target: 95%)
  - [ ] Document solutions
  - [ ] Implement fixes

- [ ] **Week 11: Optimization**
  - [ ] Fine-tune acceleration windows
  - [ ] Optimize slow searches
  - [ ] Refine quality thresholds
  - [ ] Expand data models if needed

- [ ] **Week 12: Handoff & Sustainment**
  - [ ] Transfer ownership to operations
  - [ ] Complete documentation
  - [ ] Establish SLAs
  - [ ] Schedule quarterly reviews

---

## Final Success Metrics

By end of Phase 4, verify:

- [ ] **Data Quality**
  - [ ] Overall quality score ≥ 95%
  - [ ] Completeness ≥ 99% (required fields)
  - [ ] Correctness ≥ 99% (valid formats)
  - [ ] Timeliness < 5 min delay
  - [ ] Uniqueness ≤ 1% duplicates

- [ ] **Classification & Organization**
  - [ ] 25+ event types defined
  - [ ] 45+ tags created
  - [ ] 85%+ tag coverage
  - [ ] Field mapping complete

- [ ] **Data Models**
  - [ ] 4 accelerated data models
  - [ ] 15+ calculated fields
  - [ ] Searches < 5 seconds
  - [ ] 80%+ analyst adoption

- [ ] **Issue Detection**
  - [ ] Misrouting < 1%
  - [ ] Malformed < 0.5%
  - [ ] All critical issues identified
  - [ ] Remediation plan created

- [ ] **Monitoring & Alerting**
  - [ ] 5+ dashboards created
  - [ ] 3+ key alerts configured
  - [ ] Quality visible to team
  - [ ] Issues tracked and trended

- [ ] **Team Adoption**
  - [ ] 80%+ of analysts using data models
  - [ ] Team trained on dashboards
  - [ ] Daily monitoring happening
  - [ ] Ownership transferred

---

## Notes Section

Use this space to track your progress and notes:

**Week 1-2 Notes**:
```
[Your notes here]
```

**Week 3-4 Notes**:
```
[Your notes here]
```

**Week 5-6 Notes**:
```
[Your notes here]
```

**Week 7-8 Notes**:
```
[Your notes here]
```

**Post-Implementation Notes**:
```
[Your notes here]
```

---

## Sign-Off

**Project Lead**: _________________ Date: _________

**Approved By**: _________________ Date: _________

**Completion Date**: _________

---

**Document Version**: 1.0
**Last Updated**: October 2025
