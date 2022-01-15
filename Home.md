# Reliability Force

[![Build Status](https://img.shields.io/circleci/build/github/j-fischer/rflib/master)](https://travis-ci.org/j-fischer/rflib) ![GitHub](https://img.shields.io/github/license/j-fischer/rflib) ![GitHub package.json version](https://img.shields.io/github/package-json/v/j-fischer/rflib) [![codecov](https://codecov.io/gh/j-fischer/rflib/branch/master/graph/badge.svg)](https://codecov.io/gh/j-fischer/rflib)

The goal of this library is to help developers to create clean, production-ready code with a high level of operational supportability.

This library is inspired by Dan Appleman's (see [Advanced Apex Programming](https://www.amazon.com/gp/product/1936754126/ref=as_li_tl?ie=UTF8&tag=apexbook-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=1936754126&linkId=2e3446c23a7a7cc6c947ec1bb2480434))
logging design pattern to collect better diagnostic information when dealing with errors in your Apex classes. This library expands
his concepts to provide detailed log information from Lightning Components and Lightning Web Components, giving developers more visibility
into the execution path on the client side, especially when dealing with production issues. The library can be configured to
automatically report any unexpected errors through Salesforce's latest technologies such as Platform Events.

## Key Features

The following lists describe some of the key features of rflib.

#### Logging Framework (package RFLIB):

-   Logger for LWC and Aura, which publishes logs the same way as Apex
-   Configuration through Custom Settings allowing for different log configurations between users
-   Aggregation of log statements when reporting
-   Using Platform Events for reporting of log statements
-   Support Batched Logging for when DML statements are not supported
-   Log Archive using Big Objects
-   Dashboard for all Object and Field permissions for Profiles and Permission Sets
-   Supports logging in Flow and Process Builder
-   Supports Salesforce Functions (NodeJS only)

#### Feature Switches (package RFLIB-FS):

-   Fully configured using Custom Metadata
-   Supports hierarchical structure (similar to Custom Settings) to override settings at the profile or user level
-   Fully supported in Flow Builder through Get Records or Apex Action

#### Trigger Framework (package RFLIB-TF):

-   Fully decoupled framework, trigger handlers work in isolation
-   Recursion tracking to allow for easy prevention of multiple executions
-   Fully configurable trigger management (activation, order, error handling, etc) using Custom Metadata

## Deploy

**The best way to add RFLIB to your environment is by installing the unlocked package.**

Alternatively, you can either clone the repository and use 'sfdx force:source:deploy' to deploy this library to your Sandbox or use the **Deploy to Salesforce**
button below to deploy it directly into your org.

Please check the [CHANGELOG file](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md) for versions, install links and package aliases.

To install package via browser:

https://login.salesforce.com/packaging/installPackage.apexp?p0=<PACKAGE_VERSION_ID>

To install latest package via SFDX CLI Plugin:

```
sfdx sforce:package:install -p <latest package ID> -w 10 -s AllUsers -u <your org alias>
```

To deploy code:

<a href="https://githubsfdeploy.herokuapp.com/?owner=j-fischer&repo=rflib&ref=master">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/src/main/webapp/resources/img/deploy.png">
</a>

To install the logger in a Salesforce Function using NodeJS:

```
npm install --save rflib
```

See the [NPM Package Registry record for more details](https://www.npmjs.com/package/rflib).