# Platform
| Technology Stack  | Quick Jump |
|     :---:      | ------------- |
| <a href="#the-bigger-diagram"><img src="https://cloud.githubusercontent.com/assets/147231/17575177/053c973c-5f1c-11e6-9e49-429daa180372.png"></a>  | <ul> <li>See <a href="#architecture-overview">Architecture overview</a> </li> <li>See <a href="#api">API</a> </li> <li>See <a href="#realtime">Realtime</a> </li> <li>See <a href="#authentication-authorization--user-management">Authentication, Authorization &amp; User Management</a> </li> <li>See <a href="#cloud">Cloud</a> </li> <li>See <a href="#server">Server</a> </li> <li>See <a href="#ui">UI</a> </li> <li>See <a href="#workflow">Workflow</a> </li> <li>See <a href="#test">Test</a> </li> <li>See <a href="#devops">DevOps</a> </li> <li>See <a href="#hybrid-mobile-development">Documentation</a> </li> <li>See <a href="#documentation">Documentation</a> </li> </ul>  |

# API
The Product_Name API bring together common services. It lives on Heroku and is built in Node.js using Firebase and other 3rd party services.
- [Heroku](#cloud)
  - [Dev: Heroku](https://dashboard.heroku.com/apps/product_name-api-dev)
  - [Prod: Heroku](https://dashboard.heroku.com/apps/product_name-api-prod)
- [Node.js](https://nodejs.org/en/)
- [Realtime services (Firebase)](#realtime) backend(s)


## Supports:
| Service | 3rd Party |
|     :---:      |     :---:      |
| Notifications  |    |
| APN  |  ✅  |
| GCM  |  ✅  |
| Search  |    |
| Slack  |  ✅  |
| Amazon s3  |  ✅  |
| Firebase |  ✅  |
| ...  | ...  |


---

# Realtime
Product_Name uses a realtime engine to store and retrieve data. 
- [Firebase](https://firebaseio.com/)
  - [Development](https://product_name-dev.firebaseio.com/)
  - [Production](https://product_name.firebaseio.com/)

# Authentication, Authorization & User Management
Currently, Product_Name authenticates users with auth0 and authorizes them with Firebase. We intend to perform all auth using Firebase, and perhaps Ionic.

- [Auth0](https://manage.auth0.com/#/) {sunsetting}
- [Firebase](https://product_name.firebaseio.com/)
- [Ionic](http://docs.ionic.io/docs/user-overview) **[Undecided]**
- See [Realtime backends](#realtime) which are 100% cloud

# Cloud
The data services, content delivery, and hosting is provided by Heroku and Firebase PaaS.
- [Heroku](https://dashboard.heroku.com/)
  - [Development](https://dashboard.heroku.com/apps/product_name-dev)
  - [Production](https://dashboard.heroku.com/apps/product_name-prod)
- See [Realtime backends](#realtime) which are 100% cloud
- See [Firebase](#realtime) which includes content delivery, hosting, and database. 

# Server
Remember these? Well, this does `not` include things like [Realtime backends](#realtime), [Cloud services](#cloud), or [Platform](#platform). This includes application servers we build and use for our front end applications, mainly our web apps. Think Javascript, Node.js, etc. 

- [Node](https://nodejs.org/en/)
- [Express](http://expressjs.com/)

# UI
Here's a [Reactive User Interfaces](http://blog.percolatestudio.com/engineering/reactive-user-interfaces/) primer. Below represents a complex array of UI components and services bundled in a way that is cohesive & reactive yet decoupled and (still) built on Ionic - for maximum agility and quality (at least in 2016).

## Base User Interface (UI) architecture
- [Ionic CSS components](http://ionicframework.com/docs/components/)
- [Ionic JS components](http://ionicframework.com/docs/api/)
- [Semantic](http://semantic-ui.com/) - {??}
- [React](https://facebook.github.io/react/docs/interactivity-and-dynamic-uis.html)

## Web
Browser only components and tools.
- [Semantic](http://semantic-ui.com/)

# Mobile
Native only components and tools.

## Hybrid
Our primary tools, components, SDKS and APIs for mobile user interfaces. A quick starter **[`tut`](https://thinkster.io/ionic-framework-tutorial/)** can be a nice way to start off.

- [Ionic platform](https://apps.ionic.io/app/product_id)
- [Ionic framework](http://ionicframework.com/docs/)
- [Ionic Creator](https://creator.ionic.io/)
- [Cordova](https://cordova.apache.org/)

## iOS
- [Ionic Publishing](http://ionicframework.com/docs/guide/publishing.html)
- [iTunes Connect](https://itunesconnect.apple.com)
- [TestFlight](https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app/app_id/testflight/information)
- [Fabric](https://www.fabric.io/canso/ios/apps/com.target.app_id/)


# Workflow
Generators, frameworks, CLIs, and more to keep us productive.
- [Ionic cli](http://ionicframework.com/docs/cli/)
- [Firebase cli](https://firebase.google.com/docs/cli/)
- [Gulp](http://gulpjs.com/)
- [Webpack](https://webpack.github.io/)
- [`jshint`](http://jshint.com/), [`jscsc`](http://jscs.info/), [`eslint`](http://eslint.org/) enabled for better quality code

# Test
A little test suite to keep the little buggies 🐛 out.
- [Mocha](https://mochajs.org/) + [Chai](http://chaijs.com/) + [Sinon](http://sinonjs.org/)
- [Karma](https://karma-runner.github.io/) configured with [Code Coverage](https://karma-runner.github.io/0.8/config/coverage.html)
- [Protractor](http://www.protractortest.org/) E2E Angular testing
- [Browser-sync](https://www.browsersync.io/) for synchronised browser testing
- Continuous integration with [Travis](https://travis-ci.com/canso/BatPhone)
- [TestFairy](http://testfairy.com/) publishing for mobile testing

# DevOps

- See [Platform/Delivery](#platform)
- See[Workflow](#workflow)
- See [Realtime](#realtime)
- See [Cloud](#cloud)
- See [Test](#test)
- See [Documentation](#documentation)

# Documentation
Somebody is going to want to use all of this stuff. 

- Github wikis
- Jekyll (for hosting and serving doc sites from `.md` files directly from source controlled `GH` repos


---


## Feedback topics

- User testing needs to better define test cases and provide feedback loop and more clarity into incident reports (crashlytics/apple)
- Less data requirements in the admin app
- Migrate AWS to Firebase file storage (aws)
- Migrate auth0 to Firebase authentication
- Analytics help with Kevin
- More documentation at the issue, PR and wiki level
- 

---
# The bigger diagram
<a href="https://cloud.githubusercontent.com/assets/147231/17575177/053c973c-5f1c-11e6-9e49-429daa180372.png"><img src="https://cloud.githubusercontent.com/assets/147231/17575177/053c973c-5f1c-11e6-9e49-429daa180372.png"></a>