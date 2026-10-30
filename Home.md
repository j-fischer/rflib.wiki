# Reliability Force Library (RFLIB)

[![Build Status](https://img.shields.io/circleci/build/github/j-fischer/rflib/master)](https://travis-ci.org/j-fischer/rflib) ![GitHub](https://img.shields.io/github/license/j-fischer/rflib) ![GitHub package.json version](https://img.shields.io/github/package-json/v/j-fischer/rflib) [![codecov](https://codecov.io/gh/j-fischer/rflib/branch/master/graph/badge.svg)](https://codecov.io/gh/j-fischer/rflib)

&#x20; &#x20;

RFLIB helps developers create clean, production-ready Salesforce code with a high level of operational supportability. Inspired by Dan Appleman's logging design patterns, RFLIB provides robust tools for logging, diagnostics, and feature toggling, ensuring better visibility and control for both development and production environments.

## Watch the Overview

[![Observability for free: accountable Salesforce code, written by people or AI agents (RFLIB 2026)](https://img.youtube.com/vi/iO3mxObzIP4/maxresdefault.jpg)](https://youtu.be/iO3mxObzIP4)

_Observability for free: accountable Salesforce code, written by people or AI agents_ — a walkthrough of what RFLIB gives you and how to use it.

## Why Choose RFLIB?

RFLIB reduces the learning curve for building enterprise-grade Salesforce applications by providing:

- **Out-of-the-box solutions** for common development challenges
- **Production-ready patterns** that scale with your org
- **Comprehensive monitoring** and debugging capabilities
- **Minimal configuration** required to get started

---

## Quick Links

- [Installation](#installation)
- [Key Features](#key-features)
- [Getting Started](#getting-started)

---

## Key Features

### Logging Framework

- **Multi-environment Support**: Logs from Apex, Lightning Components (LWC/Aura), Flows, and OmniStudio.
- **Advanced Log Management**: Features include batched logging, log aggregation, and platform event-based reporting.
- **Log Archiving**: Store logs in Big Objects for querying beyond Salesforce’s 72-hour limit.
- **Integrated Dashboards**: Real-time and historical log review with filtering capabilities.
- **Platform Diagnostics**: Report Salesforce's own failures — batch Apex errors, screen flow errors, and platform status alerts — as log events, so they reach the same dashboards, notifications, and forwarders as your own logs.
- **Log Aggregation**: Use the observability feature to see error counts on daily and weekly basis, helping you identify when to take action and which errors to prioritize before reviewing the entire set of log messages. 

### Feature Switches

- **Hierarchical Configuration**: Manage switches at user, profile, public group, or global levels.
- **Toggle Features**: Deploy features hidden from users, enable A/B testing, or deactivate integrations during outages.
- **Support Across Salesforce Tools**: Compatible with Apex, LWC, Aura, Flows, and Validation Rules.

### Trigger Framework

- **Decoupled Design**: Manage triggers with configurable activation, error handling, and recursion tracking.
- **Custom Metadata Driven**: Configure triggers and handlers dynamically without code changes.

### HTTP Mocking Framework

- **Seamless Testing**: Simulate HTTP responses in Salesforce for integration testing without external dependencies.
- **Customizable Behavior**: Configure mock endpoints and payloads via Custom Metadata.
- **Use Cases**: Ideal for web service integrations development while the web service endpoint is developed in parallel.

### Retryable Actions

- **Asynchronous Processing**: Handle failing actions with up to 8 retry attempts.
- **Use Cases**: Ideal for web service integrations or other critical asynchronous operations.

### Application Events

- **Business Insights**: Track feature adoption, integration performance, and other key activities.
- **Dashboards**: Analyze trends and operational metrics in real-time.

---

## Installation

**The easiest way to add RFLIB is via an unlocked package:**

### Install Using Browser

[Click here to install RFLIB](https://login.salesforce.com/packaging/installPackage.apexp?p0=<PACKAGE_VERSION_ID>)

### Install via SFDX CLI

```bash
sf package install --package <latest_package_ID> -w 10 -o <your_org_alias> -w 10
```

For advanced setups, clone the repository and deploy using:

```bash
sf project deploy start -o <your_org_alias>
```

---

## Getting Started

### For New Users (Recommended Learning Path)

**Step 1: Install and Set Up**

1. [Install RFLIB](#installation) using the unlocked package
2. Review [Global Config Settings](https://github.com/j-fischer/rflib/wiki/Global-Config-Settings) to learn about the highest level of configuration settings

**Step 2: Start with Logging**

1. [Getting Started with Logging](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Logging) - Learn how to instrument your code with logging
2. [Logger Settings](https://github.com/j-fischer/rflib/wiki/Logger-Settings) - Configure logging for your environment and users
3. [Ops Center Log Monitor](https://github.com/j-fischer/rflib/wiki/Ops-Center-Logging-Dashboard) - Monitor your logs

**Step 3: Add Advanced Features**

1. [Feature Switches](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Feature-Switches) - Control feature rollouts
2. [Application Events](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Application-Events) - Track business metrics

**Step 4: Explore Specialized Features** (as needed)

- [Platform Diagnostics](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Platform-Diagnostics) - For reporting Salesforce's own batch, flow, and platform failures as log events
- [Trigger Framework](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-the-Trigger-Framework) - For trigger management
- [Retryable Actions](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Retryable-Actions) - For reliable async processing
- [HTTP Mocking](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-HTTP-Mocking) - For advanced integration development
- [Node / LWR Logger](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-the-Node-LWR-Logger) - For server-side logging from Node.js / Lightning Web Runtime
- [SOQL Builder](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-SOQL-Builder) - For safe and dynamic query building
- [Utilities](https://github.com/j-fischer/rflib/wiki/Utilities) - Helper classes for Strings and Collections

### Forward Logs to External Systems

- [Azure App Insights](https://github.com/j-fischer/rflib/wiki/Logging-to-Azure-App-Insights) - Forward log events to Application Insights
- [OpenTelemetry](https://github.com/j-fischer/rflib/wiki/Logging-to-OpenTelemetry) - Vendor-neutral OTLP/HTTP forwarding
- [AWS CloudWatch](https://github.com/j-fischer/rflib/wiki/Logging-to-AWS-CloudWatch) - Forward log events to CloudWatch Logs
- [Slack](https://github.com/j-fischer/rflib/wiki/Logging-to-Slack), [Microsoft Teams](https://github.com/j-fischer/rflib/wiki/Logging-to-Microsoft-Teams), [Google Chat](https://github.com/j-fischer/rflib/wiki/Logging-to-Google-Chat) - Real-time notifications for severe log events
- [Pharos](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Pharos-Integration) - External analytics and error intelligence

### Security and Compliance

- [Security Questionnaire for Enterprise Evaluation](https://github.com/j-fischer/rflib/wiki/Security-Questionnaire-for-Enterprise-Evaluation) - Pre-answered enterprise security questionnaire to hand to your security team

### Quick Reference

- [Demo Project](https://github.com/j-fischer/rflib-demo) - See complete examples
- [Ops Center Overview](https://github.com/j-fischer/rflib/wiki/Ops-Center-Overview) - Central monitoring hub

---

## Support

For assistance, please refer to our [Wiki](https://github.com/j-fischer/rflib/wiki) or contact us via [GitHub issues](https://github.com/j-fischer/rflib/issues).

Happy Coding!
