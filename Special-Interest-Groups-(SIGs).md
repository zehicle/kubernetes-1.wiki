Special interest groups are for discussing subtopics within the broader Kubernetes project among interested contributors.

## Mechanics

* Create a group with at least 2 owners: kubernetes-sig-foo@googlegroups.com
  * Put a description of the topic in the welcome message
* Ask a repo maintainer to create a github label, if one doesn't already exist: area/foo
* If you wish, create a new [kubernetes.slack.com](http://kubernetes.slack.com) channel (#sig-foo).  Users can join at [slack.kubernetes.io](http://slack.kubernetes.io).
* Organize video meetings as needed. No need to wait for [Thursday Community Hangout](https://docs.google.com/document/d/1VQDIAB0OqiSjIHI8AWMvSdceWhnz56jNpZrLs6o7NJY/edit#) to discuss. Can report summary of SIG activities there.
 * Request a Zoom account from @sarahnovotny if you expect more than 30 attendees or attendees from China.
 * add the meeting to the community meeting calendar by inviting cgnt364vd8s86hr2phapfjc6uk@group.calendar.google.com.
* Use existing proposal and PR process
* Announce new SIG on kubernetes-dev@googlegroups.com and ask a repo maintainer to add it to this wiki
* Submit a PR to add any SIG-related docs, schedules, roadmaps, etc. to docs/devel/sigs/
* Slack activity is archived at [kubernetes.slackarchive.io](http://kubernetes.slackarchive.io).  To start archiving a new channel invite the slackarchive bot to the channel via `/invite @slackarchive`

## Groups

| Name | Leads | Group | Slack Channel | Meetings |
|------|-------|-------|---------------|----------|
| [API Machinery, Plugins, Principles](https://github.com/kubernetes/kubernetes/wiki/SIG-API-Machinery) | [@lavalamp (Daniel Smith, Google)](https://github.com/lavalamp) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-api-machinery) | [#sig-api-machinery](https://kubernetes.slack.com/messages/sig-api-machinery/) | ??? |
| [Auth](https://github.com/kubernetes/kubernetes/wiki/SIG-Auth) | [@ erictune (Eric Tune, Google)](https://github.com/erictune) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-auth) | [#sig-auth](https://kubernetes.slack.com/messages/sig-auth/) | ??? |
| [Autoscaling](https://github.com/kubernetes/kubernetes/wiki/SIG-Autoscaling) | [@jsz (Leon Szpilewski, Google)](https://github.com/jsz) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-autoscaling) | [#sig-autoscaling](https://kubernetes.slack.com/messages/sig-autoscaling/) | Biweekly (or triweekly) on Thurs at 0830 PT |
| [AWS](https://github.com/kubernetes/kubernetes/wiki/SIG-AWS) | [@justinsb (Justin Santa Barbara)](https://github.com/justinsb)<br>[@mfburnett (Mackenzie Burnett)](https://github.com/mfburnett) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-aws) | [#sig-aws](https://kubernetes.slack.com/messages/sig-aws/) | TBD |
| [Big Data](https://github.com/kubernetes/kubernetes/wiki/SIG-big-data) | [@zmerlynn (Zach Loafman, Google)](https://github.com/zmerlynn)<br>[@timothysc (Timothy St. Clair, Red Hat)](https://github.com/timothysc)<br>[@wattsteve (Steve Watt, Red Hat)](https://github.com/wattsteve) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-big-data) | [#sig-big-data](https://kubernetes.slack.com/messages/sig-big-data/) | Bi-weekly on Mondays at 1300 PT |
| [Cluster Ops] (https://github.com/kubernetes/kubernetes/wiki/SIG-Cluster-Ops) | [@zehicle (Rob Hirschfeld, RackN)](https://github.com/zehicle) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-cluster-ops) | [#sig-cluster-ops](https://kubernetes.slack.com/messages/sig-cluster-ops) | Weekly Fridays @ 1 PT |
| [Configuration](https://github.com/kubernetes/kubernetes/wiki/SIG-Configuration) | [@jackgr (Jack Greenfield, Google)](https://github.com/jackgr)<br>[@bgrant0607 (Brian Grant, Google)](https://github.com/bgrant0607)<br>[@ghodss (Sam Ghods, Box)](https://github.com/ghodss) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-config) | [#sig-configuration](https://kubernetes.slack.com/messages/sig-configuration/) | Weekly on Wednesdays at 1300 PT |
| [Federation](https://github.com/kubernetes/kubernetes/wiki/SIG-Federation) | [@quinton-hoole (Quinton Hoole, Google)](https://github.com/quinton-hoole) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-federation) | [#sig-federation](https://kubernetes.slack.com/messages/sig-federation/) | ??? |
| [Network](https://github.com/kubernetes/kubernetes/wiki/SIG-Network) | [@thockin (Tim Hockin, Google)](https://github.com/thockin)<br> [@dcbw (Dan Williams, Red Hat)](https://github.com/dcbw) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-network) | [#sig-network](https://kubernetes.slack.com/messages/sig-network/) | (unknown frequency) 0700 Fridays |
| [Node](https://github.com/kubernetes/kubernetes/wiki/SIG-Node) | [@dchen1107 (Dawn Chen, Google)](https://github.com/dchen1107)<br>[@jonboulle (Jonathan Boulle, CoreOS)](https://github.com/jonboulle)<br>[@derekwaynecarr (Derek Carr, Red Hat)](https://github.com/derekwaynecarr) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-node) | [#sig-node](https://kubernetes.slack.com/messages/sig-node/) | Weekly on Wednesdays at 11:00 PT |
| [Openstack](https://github.com/kubernetes/kubernetes/wiki/SIG-Openstack) | @tallmartin (Martin Burr, Google) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-openstack) | [#sig-openstack](https://kubernetes.slack.com/messages/sig-openstack/) | Biweekly on Tuesdays at 14:00 PT |
| [Scalability](https://github.com/kubernetes/kubernetes/wiki/SIG-Scalability) | [@lavalamp (Daniel Smith, Google)](https://github.com/lavalamp)<br>[@countspongebob (Bob Wise, Samsung SDS)](https://github.com/countspongebob)<br>[@jbeda (Joe Beda)](https://github.com/jbeda) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-scale) | [#sig-scale](https://kubernetes.slack.com/messages/sig-scale/) | Weekly on Thursdays at 0900 PT |
| [Scheduling](https://github.com/kubernetes/kubernetes/wiki/SIG-Scheduling) | [@davidopp (David Oppenheimer, Google)](https://github.com/davidopp)<br>[@timothysc (Timothy St. Clair, Red Hat)](https://github.com/timothysc) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-scheduling) | [#sig-scheduling](https://kubernetes.slack.com/messages/sig-scheduling/) | Alternate between Mondays at 1 PM PT and Wednesdays at 12:30 AM PT |
| [Storage](https://github.com/kubernetes/kubernetes/wiki/SIG-Storage) | [@saad-ali (Saad Ali, Google)](https://github.com/saad-ali)<br>[@markturansky (Mark Turansky, Red Hat)](https://github.com/markturansky) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-storage) | [#sig-storage](https://kubernetes.slack.com/messages/sig-storage/) | Bi-weekly Tuesdays 11 AM PST (or more frequently) |
| [Testing](https://github.com/kubernetes/kubernetes/wiki/SIG-Testing) | [@ihmccreery (Isaac Hollander McCreery, Google)](https://github.com/ihmccreery) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-testing) | [#sig-testing](https://kubernetes.slack.com/messages/sig-testing/) | [Tuesdays at 10:30 AM PT](https://zoom.us/j/553910​341) |
| [UI](https://github.com/kubernetes/kubernetes/wiki/SIG-UI) | [@bryk (Piotr Bryk, Google)](https://github.com/bryk)<br> (others?) | [Group](https://groups.google.com/forum/#!forum/kubernetes-sig-ui) | [#sig-ui](https://kubernetes.slack.com/messages/sig-ui/) | Bi-weekly Wednesdays at 9 AM PT |

## Other possible groups

* QoS
* Multi-tenancy, identity, auth, security (kerberos, encryption etc)
* Cloud provider API, cluster deployment
* Change, event, and metric history, analytics, accounting, and reporting
* Resource brokers: Kubernetes-Mesos, YARN
* CLI
