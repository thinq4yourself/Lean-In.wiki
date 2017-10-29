A Sample Tracking Playbook

## Contents
- [Milestone Targets](#milestone-targets-)
- [Issue Tracking](#issue-tracking)
- [Google Analytics Dashboards](#google-analytics)
  - [Behavior reporting](#ga-event-reporting---dev)
- [Event mapping](#event-mapping) (requirements)
- [Dashboard metrics](#dashboard-metrics) (requirements)
- [Segment tracking](#segment-tracking)
- [Tech stack](#tech-stack)
  - [Segment docs](#segment-documentation-to-know)
  - [AnalyticsUtil](#analytics-utility)
- [Bonus](#the-importance-of-data)

## Issue tracking
The majority of issues related to this topic can be found in the following milestone:
### - [`📊 Analytics Suite`](#)


## Google Analytics
Google Analytics (GA) is our current method of analyzing and configuring complex data queries based on user interactions. GA allows us to set up complex data configurations such as custom metrics, attributes, segments, goals, and more to help make more sense out of the seemingly infinite amount of possibilities to look at raw behavior data. For the purposes of this section we focus on the custom dashboard reports, [how to share them as templates](https://support.google.com/analytics/answer/1326774?rd=1), and would rather each user focus on learning how to use the core feature of GA. 

We highly recommend enrolling in the [Analytics University](https://analyticsacademy.withgoogle.com/explorer?utm_campaign=portalpage) which offers free, online courses on Analytics and other data analysis tools. For general help with GA, see their [extensive help center](https://support.google.com/analytics/answer/4553001?hl=en).

### Behavior reporting overview
The below table of reports is a collection of event, page/screen, and user tracking reports and templates available. The templates let you can replicate dashboard reports to new GA views quite easily. 

To help in choosing a report to view or update, `All Mobile Data` view is used for all data captured within the mobile app, and the `User Mobile Data` view includes all data tracked with an associated user-id*. Eventually, most of the relevant data will be found by user trait, and All Mobile Data can be used to view both users and visitors. 

#### Help: [Unit 5, Lesson 6: Custom reports and dashboards](https://analyticsacademy.withgoogle.com/course/1/unit/5/lesson/6)

### Dashboards and Reports - **`Live`**
| Dashboard Report | Property        | View           | Template   |
| ------------- |:-------------:|-------------|-------------|
| 📊 [**`Acquisition`**](#) | product_name-prod      | All Mobile Data | 📋 [*Acquisition*](#) |
| 📊 [**`Activation`**](#) | product_name-prod      | All Mobile Data | 📋 [*Activation*](#) |
| 📊 [**`Engagement`**](#) | product_name-prod      | All Mobile Data | 📋 [*Engagement*](#) |
| 📊 [**`Referral`**](#) | product_name-prod      | All Mobile Data | 📋 [*Referral*](#) |
| 📊 [**`Retention`**](#) | product_name-prod      | All Mobile Data | 📋 [*Retention*](#) |
|       |  |  |  |
| 📊 [**`Acquisition`**](#) | product_name-prod      | User Mobile Data | 📋 [*Acquisition*](#) |
| 📊 [**`Activation`**](#) | product_name-prod      | User Mobile Data | 📋 [*Activation*](#) |
| 📊 [**`Engagement`**](#) | product_name-prod      | User Mobile Data | 📋 [*Engagement*](#) |
| 📊 [**`Referral`**](#) | product_name-prod      | User Mobile Data | 📋 [*Referral*](#) |
| 📊 [**`Retention`**](#) | product_name-prod      | User Mobile Data | 📋 [*Retention*](#) |

### Dashboards and Reports - **`Dev`**
| Dashboard Report | Property        | View           | Template   |
| ------------- |:-------------:|-------------|-------------|
| 📊 [**`Acquisition`**](#) | product_name-dev     | All Mobile Data | 📋 [*Acquisition*](#) |
| 📊 [**`Activation`**](#) | product_name-dev     | All Mobile Data | 📋 [*Activation*](#) |
| 📊 [**`Engagement`**](#) | product_name-dev     | All Mobile Data | 📋 [*Engagement*](#) |
| 📊 [**`Referral`**](#) | product_name-dev     | All Mobile Data | 📋 [*Referral*](#) |
| 📊 [**`Retention`**](#) | product_name-dev     | All Mobile Data | 📋 [*Retention*](#) |
|       |  |  |  |
| 📊 [**`Acquisition`**](#) | product_name-dev     | User Mobile Data | 📋 [*Acquisition*](#) |
| 📊 [**`Activation`**](#) | product_name-dev     | User Mobile Data | 📋 [*Activation*](#) |
| 📊 [**`Engagement`**](#) | product_name-dev     | User Mobile Data | 📋 [*Engagement*](#) |
| 📊 [**`Referral`**](#) | product_name-dev     | User Mobile Data | 📋 [*Referral*](#) |
| 📊 [**`Retention`**](#) | product_name-dev     | User Mobile Data | 📋 [*Retention*](#) |

> To learn more about how Google Analytics works with user and visitor views, check out [About the User ID feature](https://support.google.com/analytics/answer/3123662?hl=en) and [Benefits of using the User ID feature](https://support.google.com/analytics/answer/3123663?hl=en). 


## GA Event reporting - **`Dev`**
#### Help: [Unit 5, Lesson 5: Behavior reports](https://analyticsacademy.withgoogle.com/course/1/unit/5/lesson/5)
| Category | Property        | View           |
| ------------- |:-------------:|-------------|-------------|
| 📈 [**`Account`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Home`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Comments`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Points`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Posts`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Post`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Profile`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Settings`**](#) | product_name-dev     | User Mobile Data |
| 📈 [**`Search`**](#) | product_name-dev     | User Mobile Data |
|       |  |  |
|       |  |  |
| 📈 [**`App`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Account`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Home`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Comments`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Points`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Posts`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Post`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Profile`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Settings`**](#) | product_name-dev     | All Mobile Data |
| 📈 [**`Search`**](#) | product_name-dev     | All Mobile Data |

---


## Event mapping
Creating a logical map of events, tags, and associated metadata will help us map and translate the metrics we wish `to` report on to our internal events that we track. Each event will have an associated tracker assigned to help standardize the funnels to `acquisition`, `activation`, `referral`, `retention` flow and associated language (used across platform like Facebook, Google, Segment, Marketo, etc). 

### Event Mapping table
#### We will maintain a working map of all the tracked events, categories, and actions:

### - [`🗺 Behavior tracking journey`](https://docs.google.com/a/canso.io/spreadsheets/d/1eB8Bde4YAeVxSSRsf8S7z4dvRvhyiiMceWYx9nIRqEk/edit?usp=sharing)

[<img width="1220" alt="screen shot 2016-08-30 at 10 31 01 am" src="https://cloud.githubusercontent.com/assets/147231/18099782/08589c6e-6e9d-11e6-9733-4c292f3a80d2.png">
](https://docs.google.com/a/canso.io/spreadsheets/d/1Mxf4gCfQ8xMrOWrTjukQKS0wdjr8ETMLiZ5PWJqQavM/edit?usp=sharing)
 
### Dashboard metrics
This is a grid of requirements for metrics related to behavior and overall health. At some point this will be depicted in dashboard reports in GA/Intercom/Chartio/etc
### - [`💹 Dashboard metrics requirements`](https://docs.google.com/a/canso.io/spreadsheets/d/1A1hjL0B9uVscT2dxEbI0jfR_v2LU1XuK0wsyCADmpVI/edit?usp=sharing)

---

## Segment tracking
Segment lets us collect customer data with one API and send it to any of the hundreds of tools for analytics, marketing, and data warehousing they support. We use the [Node.js](https://segment.com/docs/sources/server/node/) source for all tracking in the hybrid mobile app, and the [Intercom](https://segment.com/docs/sources/cloud-apps/intercom/) source for tracking events in Intercom back through Segment. For future data sources, such as [Mailchimp](https://segment.com/docs/sources/mailchimp) or [Hubspot](https://segment.com/docs/sources/hubspot), [iOS](https://segment.com/docs/sources/mobile/ios), and [analytics.js](https://segment.com/docs/sources/website/analytics.js), we will update the docs here when activated.

![](https://cloud.githubusercontent.com/assets/147231/18140468/7d2acc6a-6f6a-11e6-9703-86bb7a678828.png)



### Debuggers and Schema
The below table breaks down schema, debugger, and workspace by [source](https://segment.com/docs/sources/). For example, `iOS` is the source we could use to track a mobile app. 

| Schema | Debugger        | Identify        | Workspace           | Write Key           |
| ------------- |-------------|-------------|-------------|:-------------:|
| [`📱 iOS`](https://segment.com/[project]/sources/[source]/debugger) | [`💡 iOS`](https://segment.com/[project]/sources/[source]/debugger) | [`👥 iOS`](https://segment.com/[project]/sources/[source]/schema/identify) |dev | ```[key]``` |
| [`📱 iOS`](https://segment.com/[project]/sources/[source]/schema/tracks) | [`💡 iOS`](https://segment.com/[project]/sources/[source]/debugger) | [`👥 iOS`](https://segment.com/[project]/sources/[source]) |live| ```[key]``` |
| | | |
| [`💻 Web App`](https://segment.com/[project]/sources/[source]/schema/tracks) | [`💡 Web App`](https://segment.com/[project]/sources/[source]/debugger) | [`👥 Web App`](https://segment.com/[project]/sources/[source]/identify) |dev| ```[key]```|
| [`💻 Web App`](https://segment.com/[project]/sources/[source]/schema/tracks) | [`💡 Web App`](https://segment.com/[project]/sources/[source]/debugger) | [`👥 Web App`](https://segment.com/[project]/sources/[source]/identify) |live| ```[key]``` |


  
### Tracking specs
There are six API calls in the Spec. They each represent a distinct type of semantic information about a customer:

- [Identify](https://segment.com/docs/spec/identify): who is the customer?
- [Track](https://segment.com/docs/spec/track): what are they doing?
- [Page](https://segment.com/docs/spec/page): what web page are they on?
- [Screen](https://segment.com/docs/spec/screen): what app screen are they on?
- [Group](https://segment.com/docs/spec/group): what account or organization are they part of?
- [Alias](https://segment.com/docs/spec/alias): what was their past identity?

> Our goal over time will be to properly implement these specs in all of the SC platform.

---


## Tech stack
For now we will instrument the app using a solution that is native to it's current stack of React Native, Node, and Firebase.

We will use [Segment](http://segment.com) to configure and track all of the event and page interactions as well as their associated metadata throughout the behaviors that occur within the mobile application.

So now it's time to learn how to properly instrument an application for user behavior. If you've never done this before it can seem daunting and unimportant, but I assure you it is one of the most important things you can learn and apply in any application. Each app is different, but Segment work across all app styles and thus, we will focus on Segment for tracking and Google Analytics for reporting.

| Stack | Prerequisites |
| ------------- |-------------|
| <ul class="contains-task-list"><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" checked="" disabled=""> <a href="https://segment.com/docs/sources/server/node/quickstart/">Getting Started - Segment for Node</a><ul class="contains-task-list"><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" checked="" disabled=""> <a href="https://segment.com/docs/sources/server/node/">Segment for Node Docs</a></li></ul></li><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" checked="" disabled=""> <a href="https://analytics.google.com/analytics/">Google analytics</a></li><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" disabled=""> <a href="https://firebase.google.com/docs/analytics/">Firebase analytics docs</a> - Coming soon<ul class="contains-task-list"><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" disabled=""> <a href="https://firebase.google.com/docs/analytics/ios/start">iOS setup</a> - Native only</li></ul></li></ul> | <ul class="contains-task-list"><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" checked="" disabled=""> <a href="https://segment.com/docs/sources/server/node/">analytics-node</a></li><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" checked="" disabled=""> <a href="http://ngcordova.com/docs/plugins/googleAnalytics/">ng-cordova - GA</a></li><li class="task-list-item"><input type="checkbox" class="task-list-item-checkbox" disabled=""> <a href="https://firebase.google.com/support/guides/firebase-ios">Upgrade firebase sdk</a> - See <a href="https://github.com/canso/BatPhone/issues/1413">#1413</a></li></ul> |


### Segment documentation to `know`
- [ 💹 Getting Started with Sources](https://segment.com/docs/sources/)
- [ 💹 Getting Started with Integrations](https://segment.com/docs/integrations/)
- [ 💹 Segment specs](https://segment.com/docs/spec/)
  - [Identify](https://segment.com/docs/spec/identify): who is the customer?
  - [Track](https://segment.com/docs/spec/track): what are they doing?
  - [Page](https://segment.com/docs/spec/page): what web page are they on?
  - [Screen](https://segment.com/docs/spec/screen): what app screen are they on?
  - [Group](https://segment.com/docs/spec/group): what account or organization are they part of?
  - [Alias](https://segment.com/docs/spec/alias): what was their past identity?

### Analytics Utility
Is could be wise to build an `AnalyticsUtil.js` to stage and manage our major tracking tags from within routes/controllers.

- [`analyticsUtils.js`](#/blob/development/src/utils/analyticsUtils.js)
- [Current tags tracked in `AnalyticsUtils`](https://github.com/canso/Lean-In/search?utf8=%E2%9C%93&q=analyticsUtils)

---


## The importance of data
![](http://www.analyticshero.com/wp-content/uploads/2012/10/ignore_facts.jpg)