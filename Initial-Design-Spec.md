# Initial Design Spec

This page contains the initial design document for grafanactl. The desired use-case is fairly specific to Platform9, but the abilities of this tool are generally applicable to any user of Grafana.

## Problem

It’s cumbersome to migrate or sync dashboards between Grafana Organizations or Instances.

## Background

We are using grafana organizations to separate domains with similar services in each domain. The dashboards in some tenants are exactly the same as dashboards in other tenants.

#### Symmetrical Grafana Orgs

* SRE Team - Has identical dashboards for dev & prod (cortex, prometheus, and k8s cluster dashboards)
* Eng Team - Has identical dashboards for dev, staging, & prod (SaaS app & k8s cluster dashboards)

In some cases, we have folders of dashboards that we like to maintain duplicates across multiple tenants:

#### Identical folders across Grafana Orgs

* SRE team & Eng team both care about k8s clusters, but also have other team-specific application dashboards.

## Requirements

The solution to this problem requires the following to be successful at Platform9.

**Some orgs are not identical, and shouldn’t receive a full sync of dashboards**

(I.e. k8s-cluster dashboards, which exist in SRE and Eng orgs, and those orgs have other very different dashboards as well..)

**Dashboards should still be editable by humans**

The grafana dashboard editor is very powerful, and intuitive. We shouldn’t limit our users to provisioned dashboards. (except for maybe in prod)

**Dashboards should be promoted through dev/staging/prod where applicable**

We should not expect changes to one copy of a replicated dashboard to be reflected on others until approval or a human interaction takes place.

**Data sources will be different across different tenants. Both different in name and in configuration.**

This should be mitigated by either trying to keep the name the same (hard to enforce), or by creating a Datasource variable on the dashboard itself, so it may be used with any prometheus datasource.

**Multi Dashboard Download/Upload**

The utility should be able to target a folder or grafana instance and download all of the files associated. It should conversely be able to target a directory and a URL and upload all of the dashboards.

**Multi-Org Dashboard Aware**

The utility should be able to target a specific organization in a grafana instance and pull all of it’s dashboards. It should be easy to quickly turn around and re-upload the dashboards to a new org.

## Potential Solutions

**CI/CD approach**

* Use our build system to drive the actions
* One job for download dashboards → store as an artifact
* One job for apply dashboards → use an artifact

**Daemon Approach**

* Long-running k8s application
* Needs a UI or CLI, and API for interacting with it
* Can provide metrics on sync state (whether one tenant is out of sync or not)

The CI/CD approach seems to be our best bet for a lightweight, low-investment solution. Ideally, the automation created here can be re-packaged first into k8s jobs, then cronjobs, and finally a daemon if we want to fully automate the process.

## Existing Tooling

Some tools already exist that may help to solve this problem

**Grafana SDK** - It’s clear that golang is the most reasonable language here, given there is a Golang SDK around the API.

**overdrive3000/grafanactl** - Has dashboard fetch/upload functionality in CLI form

* Pros: Good CLI UX. Enables search and list of folders and dashboards. Supports config files.
* Cons: Doesn’t use any Grafana SDK. Does not support multi-dashboard download without additional scripting.

**retzkek/grafanactl** - Has dashboard fetch/upload functionality in CLI

* Pros: Supports multi-dashboard download. Supports additional headers
* Cons: Does not support folders. Doesn’t use any Grafana SDK. Doesn’t support a config file (must use args), Looks unmaintained.

In the end, it makes the most sense for us to write our own utility using the Grafana SDK. In order to use either of the 3rd-party utilities, we at minimum would need to write shell scripts to automate the process, and dealing with JSON in Bash is not the most enjoyable. Wrapping the script in python is also a possible option, but doing shell calls from python to a golang app is pretty ugly. By process of elimination, this doesn’t really leave us with many options other than to write our own golang CLI.
