# Why we are here
We are building the ___________ for ___________, an app that ___________. [Project brief]


# Things to remember
Ask a lot of questions. Ask for demos. Ask for documentation. Ask for whatever you need. Start with your project lead or product owner. Everyone is accessible and awaiting your badassery.

# Communications
We all try to communicate just enough - not too much and not too less.

## Slack
We general use Slack of all communications, and we have Slack channels where we try to keep most team communications:

- `#c-[client]-[project]` - The main channel for the team. Team wide messages and releases are announced here, and sometimes stand ups occur in here.
- `#c-[client]-[plans]` - Where all the plans are made.
- `#c-[client]-[users]` - A channel to share and discuss user feedback. This team loves their users.
- `#c-[client]-[cooler]` - Random, non specific, likely nothing to do with anything else.
- `#c-[client]-[nerd-herd]` - All things engineering nerdherdery and geekdom. Solve problems, share knowledge, etc

## Github
All sprint planning gets done in here, as well as wikis, issues, bugs, PRs, milestones, and of course code. We use Githib comments in PRs as much as possible for code reviews, and in commits. We use GitHub as the central product repository for the project and it is hooked into everything else (like Travis CI, Slack, Waffle, time tracking, and more). Commit messages are thing to craft and master.

- [`Milestones`](https://github.com/[org]/[repo]/milestones)
- [`Issues`](https://github.com/[org]/[repo]/issues)
- [`Pull requests`](https://github.com/[org]/[repo]/pulls)
- [`Wiki`](https://github.com/[org]/[repo]/wiki)
- [`Pulse`](https://github.com/[org]/[repo]/pulse)
- [`Graphs`](https://github.com/[org]/[repo]/graphs/contributors)

## Waffle (or Zenhub)
We use Waffle to plan and track the project. We run a lean project, a hybrid model that takes a lot from disciplines like Agile, Scrum and Kanban. Waffle let's the entire team collaborate in sprint planning and tracking, estimation, and more on a Kanban style board, using just the issues from Github. Waffle tracks issues, labels, milestones and pull requests. 

- [Join Waffle](https://waffle.io/canso/[project]/join)

## Google Hangouts
The team, at this time, prefers google Hangouts. We have two rooms which we use consistently. Be sure to sign in with your Canso Google account.

- [[client]-daily](https://hangouts.google.com/hangouts/_/canso.io/[client]-daily?authuser=0) is used for `daily` standups. We start on time 98% of the time.
- [[client]-weekly](https://hangouts.google.com/hangouts/_/canso.io/[client]-weekly?authuser=0) is used for `weekly` wrap ups and sprint planning. We start on time 75% of the time but have tweaked our workflow to get it to 98%+

# Platform code
We're building a mobile app, yes, but if you've looked at our architecture, you see we have ourselves an actual platform, with a mobile app, an API, and an admin app. All of these apps are in one Git repo, right here at [[client]](https://github.com/canso/[client]).

We use Github folders to separate each app, so there's some things to consider before getting started. Each app below will `need` to be cloned into it's own directory. Here is a suggested setup:

```
$ git clone -b api/development git@github.com:[org]/[repo].git [project]/[api]
$ git clone -b admin/development git@github.com:[org]/[repo].git [project]/[web]
$ git clone -b mobile/development git@github.com:[org]/[repo].git [project]/[mobile]
```

Then, whenever you are working with a specific app, you can go into that directory to work on it. This keeps us from conflicts in local NPM modules, .gitignore, and more. For example:

```
$ cd [project]/mobile
$ git pull
$ git checkout mobile/development
$ git branch mobile/#1234-mynew-branch

... code the things ...

$ git add --all
$ git commit - "Updated #1234. Did a bunch of specific work on this thing."
$ git push origin "mobile/#1234-mynew-branch"
```

## Mobile app
A hybrid mobile app built in Javascript. We rely on Gulp, Webpack, Ionic and Cordova to build and publish the app, and some basic things like routing and a bit of DI. To get it setup, you'll want a nice hybrid mobile dev environment on a Mac OSX machine with XCode and all the basic in README.md. 

The two main branches are:

- [`[project]/development`](https://github.com/[org]/[project]/tree/mobile/development)
- [`[project]/production`](https://github.com/[org]/[project]/tree/mobile/development)

## API app
A javascript web app built in Javascript using Node.js and Firebase. To get the app, 

- [`api/development`](https://github.com/[org]/[project]/tree/api/development)
- [`api/production`](https://github.com/[org]/[project]/tree/api/production)

## Admin app
A javascript web app built in Javascript using Angular, Node.js, Webpack, and Firebase. 

> To check out the app, [login and try](https://goo.gl/IyjYTR)

- [`admin/v2/development`](https://github.com/[org]/[project]/tree/admin/v2/development)
  - [`admin/development`](https://github.com/[org]/[project]/tree/admin/development) {legacy}
- [`admin/production`](https://github.com/[org]/[project]/tree/admin/production)

## Getting to work with branches
We never do work on `development` branches, we only merge into them. We never branch from `production` unless we are patching production.

When we work on something new, we create a new branch with the ticket ID and feature/task name. For example, if we were going to pick up and work on [Issue #1172](https://github.com/[org]/[project]/issues/1172) (API/Admin: Authenticate with custom firebase token for auth rules to take effect), we would create a new branch like so:

- [`mobile/1172-firebase-token`](https://github.com/[org]/[project]/tree/admin/%231172-firebase-token)

> Notice the branch start with the issue number, followed by a dash, then a brief title.

You will want to reference this throughout your commit history. You can also add tags to your commits to waffle can automagically move your issues to the appropriate swim lane (`Dev Done` / `Ready for Testing`, etc)

When you are done testing this new awesome work of yours, you create a PR and assign to @[lead] or @[senior_dev]. 

## Access Required
If you need access you'll get it, ideally we'd want anyone on the team to hook up anyone else.  However, somethings are a little more complicated.  For those things see @think4yourself or @thekbb
- [Ionic app](https://apps.ionic.io/app/[id]/)
- [AWS](https://[org].signin.aws.amazon.com/console)
- Heroku
- FireBase
- Auth0 

## Getting Started Guides
Here’s some helpful wiki pages to get started with. Most of it is a work in progress:

- https://github.com/[org]/[project]/wiki/A-Lean-Software-Guide
- https://github.com/[org]/[project]/wiki/Architecture:-Stack
- https://github.com/[org]/[project]/wiki/Continuous-Integration
- https://github.com/[org]/[project]/wiki/Build-Process (for mobile)
- https://github.com/[org]/[project]/wiki/A-Lean-UX-Guide (for UX)
- https://github.com/[org]/[project]/wiki/A-Productivity-Guide