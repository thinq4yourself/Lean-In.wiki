> "Minimal code review is better than no code review. A developer merging their own code into a development branch is destructive."

### The intent and purpose of PR templates
- [Helping people contribute to your project](https://help.github.com/articles/helping-people-contribute-to-your-project/)
- [Creating a PR template for your repository](https://help.github.com/articles/creating-a-pull-request-template-for-your-repository/)

### Creating your PR template
#### [Choose your own adventure](https://www.talater.com/open-source-templates/) with [The Curious Case of the Issue and Pull Request Template](https://www.talater.com/open-source-templates/)
[![](https://www.talater.com/open-source-templates/img/cover.jpg)](https://www.talater.com/open-source-templates/)

---

###Template
The template resides in `.github/PULL_REQUEST_TEMPLATE.md`
It will automatically put this in each PR

```
#### What's this PR do?
#### Where should the reviewer start?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant tickets?
#### Before/After Screenshots (if appropriate)
#### Questions:
- **Is there a blog post?**
- **Does the knowledge base or Wiki need an update?**
- **Does this add new dependencies? Which ones?**
```

----

###Example - (pull request [#443](https://github.com/canso/Lean-In/pull/1))
> Note: Fabricated. Not a real PR/issue breakdown.

Fixes [#1](https://github.com/canso/Lean-In/issues/1), [#2](https://github.com/canso/Lean-In/issues/2), [#3](https://github.com/canso/Lean-In/issues/3) and [#4](https://github.com/canso/Lean-In/issues/4)

#### What's this PR do?
- Revert back to original style of notifications and re-add custom/test  [push.js](#) 
- manually parse csv for emails assuming they are in the first column [bulkInvite.js](#)
- implement notifications for starred and circled comments [src/services/push.js
](#)
- etc...

#### Where should the reviewer start?
- Existing file (`src/services/push.js`) should be code reviewed. 
- Existing file (`src/services/firebase/bulkInvite.js`) should be code reviewed. 
- Test app with new notification types. 

#### How should this be manually tested?
1. Tap link in notification section that reads " [... example ...](#)"
1. Swipe action to the left
1. Note that it changes to yellow

**Note:** This should all work exactly the same while "viewing" notifications. 

#### Any background context you want to provide?
There was a ton of logic added to [src/services/push.js
](#/src/services/push.js) that will be used with the new update. (see below under, "Does this add new dependencies").

#### What are the relevant tickets?
[#1](https://github.com/canso/Lean-In/issues/1), [#2](https://github.com/canso/Lean-In/issues/2), [#3](https://github.com/canso/Lean-In/issues/3) and [#4](https://github.com/canso/Lean-In/issues/4)

#### Screenshots (if appropriate)
**Before**  
<img width="500" src="https://cloud.githubusercontent.com/assets/8903473/16163452/ed7c09d6-349e-11e6-9e0e-191c1cb921cb.png">  
**After**  
<https://cloud.githubusercontent.com/assets/8903473/16163649/148086a0-34a0-11e6-9f26-224bdc65be92.png">  


#### Questions:
- **Is there a blog post?**
Yes.
- **Does the knowledge base or Wiki need an update?**
Maybe.
- **Does this add new dependencies? Which ones?**
Yes - [push.js](#/src/services/push.js) and [firebase](#/src/services/firebase.js) (internal dependency, but only based on usage of [bulkimport](#/src/services/firebase/bulkInvite.js)). Make sure to run `$ npm install bulkusage`