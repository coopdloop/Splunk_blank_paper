# Splunk Data Onboarding & Validation Framework

A comprehensive, production-ready framework for implementing data tagging, event typing, data models, and quality validation in Splunk. Take your data from raw discovery through complete quality monitoring in 8 weeks.

## 🚀 Quick Start

This repository provides everything needed to onboard and validate data across **7 Splunk indexes**:
- **Core**: `netfw`, `netauth`, `osnix`, `netops`
- **Secondary**: `ib_dns_capture`, `ib_syslog`
- **Default**: `main`

**⏱️ Timeline**: 50-60 hours over 8 weeks (start with 4 core indexes, extend to all 7)
**👥 Team Size**: 2-3 people recommended
**📊 First Results**: Week 2 (data profiling complete)

**📖 New to these indexes?** Start with [INDEX_REFERENCE.md](INDEX_REFERENCE.md) for descriptions and use cases.

## What's Included

- **Documentation**: Phase-by-phase guides for beginners and advanced users
- **Query Templates**: Ready-to-run Splunk queries for every task
- **Data Models**: Configuration examples for each index
- **Automation Scripts**: Python utilities for data discovery and quality scoring
- **Templates**: CSV/YAML files for tracking decisions and configurations
- **Dashboards**: Pre-built monitoring and quality assessment dashboards

## The Problem This Solves

You have data flowing into multiple indexes with:
- ❌ No consistent tagging or classification
- ❌ Unknown field mappings and inconsistencies
- ❌ Data that may be in the wrong index
- ❌ Malformed or incomplete events
- ❌ No visibility into data quality

This framework provides the tools and methodology to:
- ✅ Understand what data you have (profiling)
- ✅ Classify events consistently (typing)
- ✅ Organize with intelligent tagging
- ✅ Build accelerated data models
- ✅ Detect and track quality issues
- ✅ Monitor ongoing data health

## Quick Navigation

| What Do You Want to Do? | Start Here |
|---|---|
| **I'm new to this** | Read [00-onboarding-overview.md](docs/00-onboarding-overview.md) first |
| **Understand current data** | Go to [01-index-profiling.md](docs/01-index-profiling.md) |
| **Discover fields** | Follow [02-field-discovery.md](docs/02-field-discovery.md) |
| **Classify events** | Use [03-event-typing.md](docs/03-event-typing.md) |
| **Create tags** | Implement [04-tagging-strategy.md](docs/04-tagging-strategy.md) |
| **Build data models** | Follow [05-data-models.md](docs/05-data-models.md) |
| **Check data quality** | Run [06-quality-checks.md](docs/06-quality-checks.md) |
| **Find misrouted data** | Use [07-misrouted-detection.md](docs/07-misrouted-detection.md) |
| **Detect malformed events** | Follow [08-malformed-events.md](docs/08-malformed-events.md) |
| **Set up monitoring** | Build [09-dashboard-setup.md](docs/09-dashboard-setup.md) |

## Directory Structure

```
splunk-data-onboarding/
├── docs/                    # Phase-based guides
├── queries/                 # Copy-paste ready SPL queries
├── templates/               # Decision tracking templates
├── data-models/             # Configuration file examples
└── scripts/                 # Automation utilities
```

## The 4-Phase Implementation

### Phase 1: Discovery & Profiling (Weeks 1-2)
Understand the data you have across all four indexes using profiling queries.

### Phase 2: Classification & Tagging (Weeks 3-4)
Define event types, create your tag taxonomy, and apply consistently.

### Phase 3: Data Modeling (Weeks 5-6)
Build accelerated data models for search performance and consistency.

### Phase 4: Quality Framework (Weeks 7-8)
Implement automated quality checks and continuous monitoring.

## Key Metrics You'll Get

After implementation, you'll have:
- **Data Profiling**: Field counts, cardinality, data types for each index
- **Event Inventory**: Catalog of all event types with documentation
- **Tag Coverage**: % of events properly tagged
- **Quality Score**: Overall data quality percentage
- **Misrouted Events**: Count and sources of events in wrong indexes
- **Malformed Rate**: % of unparseable or incomplete events
- **Field Consistency**: Standardization metrics across similar events

## For Different Skill Levels

### Beginners
- Start with "Onboarding Overview" to learn Splunk concepts
- Follow Phase 1 & 2 step-by-step
- Use the provided query templates without modification
- Reference the checklists for each phase

### Intermediate Users
- Skim the overview, jump to your phase of interest
- Customize queries for your environment
- Extend the templates with additional metrics
- Adapt data models to your use cases

### Advanced Users
- Use as a reference architecture
- Customize automation scripts for your CI/CD
- Build on the quality frameworks
- Integrate with your existing tools

## Requirements

- Splunk instance with search access
- Administrator access (for data model and app creation)
- Familiarity with Splunk Query Language (SPL)
- Python 3.7+ (for automation scripts)

## Usage

1. **Start with Phase 1**: Profile your current data
2. **Document findings**: Use the templates to track what you discover
3. **Implement Phase 2**: Create consistent classification
4. **Build Phase 3**: Create data models
5. **Deploy Phase 4**: Activate quality monitoring

Each phase builds on the previous, but you can adapt based on your timeline.

## File Structure Guide

### `queries/`
Organized by function:
- `index-profiling/` - Profile data volume and sources
- `field-discovery/` - Identify and analyze fields
- `event-typing/` - Classify event types
- `quality-checks/` - Validation rules
- `misrouted-detection/` - Find wrong-index data
- `malformed-detection/` - Identify parsing errors

### `templates/`
Reusable templates:
- `event-type-template.md` - Document new event types
- `tag-taxonomy.csv` - Build your tag taxonomy
- `field-mapping.csv` - Standardize field names
- `quality-thresholds.yaml` - Define quality targets

### `data-models/`
Configuration examples for accelerated data models in each index.

### `scripts/`
Python utilities for automation and reporting.

## Common Tasks Quick Reference

### "I want to see what data is in netops"
→ Use queries in `queries/index-profiling/` and follow [01-index-profiling.md](docs/01-index-profiling.md)

### "I need to find events in the wrong index"
→ Follow [07-misrouted-detection.md](docs/07-misrouted-detection.md)

### "Show me malformed data"
→ Use [08-malformed-events.md](docs/08-malformed-events.md)

### "Create a data model"
→ Follow [05-data-models.md](docs/05-data-models.md) and templates in `data-models/`

### "Set up quality monitoring"
→ Build from [09-dashboard-setup.md](docs/09-dashboard-setup.md)

## Support & Customization

The guides are written to be:
- **Self-contained**: Each phase can mostly stand alone
- **Adaptable**: Customize queries, tags, and thresholds for your environment
- **Progressive**: Start simple, add complexity as needed
- **Documented**: Every query includes explanation of what it does

## Repository Layout

```
splunk-data-onboarding/
├── .git/                                  # Git version control
├── .gitignore                             # Git ignore rules
├── README.md                              # This file
├── GETTING_STARTED.md                     # 5-min quick start
├── CHECKLIST.md                           # Task tracking
├── PROJECT_SUMMARY.md                     # Complete deliverables
│
├── docs/                                  # 📚 All guides here
│   ├── 00-onboarding-overview.md
│   ├── 01-index-profiling.md
│   ├── 02-field-discovery.md
│   ├── 03-event-typing.md
│   ├── 04-tagging-strategy.md
│   ├── 05-data-models.md
│   ├── 06-quality-checks.md
│   ├── 07-misrouted-detection.md
│   ├── 08-malformed-events.md
│   └── 09-dashboard-setup.md
│
├── templates/                             # 📋 Reusable templates
│   ├── event-type-template.md
│   ├── tag-taxonomy.csv
│   ├── field-mapping.csv
│   └── quality-thresholds.yaml
│
├── queries/                               # 📊 Splunk query folders
│   ├── index-profiling/
│   ├── field-discovery/
│   ├── event-typing/
│   ├── quality-checks/
│   ├── misrouted-detection/
│   └── malformed-detection/
│
├── data-models/                           # ⚙️ Data model configs
│   ├── netfw-datamodel.conf
│   ├── netauth-datamodel.conf
│   ├── osnix-datamodel.conf
│   ├── netops-datamodel.conf
│   └── .gitkeep
│
└── scripts/                               # 🔧 Python utilities
    └── .gitkeep
```

## Getting Started

**Start Here** (5-minute setup):
```bash
# 1. Clone or navigate to the repository
cd splunk-data-onboarding

# 2. Read the quick start
cat GETTING_STARTED.md

# 3. Review your project timeline
cat CHECKLIST.md
```

**Then Read**:
1. `docs/00-onboarding-overview.md` - Understand the framework (15 min)
2. `GETTING_STARTED.md` - Quick start guide (10 min)
3. Begin with Phase 1: `docs/01-index-profiling.md`

## Contributing

This is a template framework. To customize for your environment:

1. Update index names in docs (replace netops, netauth, osnix, netfw)
2. Customize `templates/field-mapping.csv` for your fields
3. Adjust `templates/quality-thresholds.yaml` for your targets
4. Add your Splunk queries to `queries/` folders
5. Track progress in `CHECKLIST.md`

## Support & Questions

Each guide is self-contained with:
- Step-by-step instructions
- Real-world examples
- Common issues & solutions
- Customization guidance

See the "For Beginners" section in any guide for concepts explanation.

---

**Repository**: Splunk Data Onboarding Framework
**Version**: 1.0
**Status**: Production Ready ✅
**Last Updated**: October 2025
**Indexes**: netfw, netauth, osnix, netops, main, ib_dns_capture, ib_syslog
**Effort**: 50-60 hours over 8 weeks (core 4 indexes) / 60-80 hours (all 7 indexes)
**Team**: 2-3 people recommended

---

## Index-Specific Guides

For detailed information about each index, see [INDEX_REFERENCE.md](INDEX_REFERENCE.md).

**Start there** if you're unsure which index to focus on or what data belongs where.
