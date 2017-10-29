![](https://insights.sei.cmu.edu/assets/content/CISecurityChecking2.png)

# Mobile app (Ionic)

## Git Workflow
The `Git` workflow is the defacto method in which to code, test, build, and deploy the `StudioConnect` application. By using advanced techniques, such as those found in Ionic, Gulp, NPM, Bower, Yeoman, Travis, Github, Apple Store, iTunes Connect, and Fabric, we can simplify and automate much of the `DevOps` app deploy workflow using standard Git workflow (`pull`, `add`, `commit`, `push`). This article steps through the various steps to develop, test and build the mobile and web Batphone apps.

## Developer Workflow 
The below git instructions should be done in a Terminal, and it reflects a mirror of the process on your local sandbox as it does in a cloud IDE terminal.  

1. **`$ git pull origin <branch>`**
2.  Build, create, test, and code all teh things <img src="https://cdn0.iconfinder.com/data/icons/thin-security/57/thin-445_bug-512.png" height="16px"> whoops, I mean <img src="https://cdn2.iconfinder.com/data/icons/flat-icons-web/40/Embed_Close-512.png" height="16px">
3.  **`ionic serve`** to emulate locally using Ionic.
4.  **`$ gulp test`** because you wrote tests (because you are a craftsman or craftswoman), and this runs them before building
5. **`$ git add --all`** 
6. **`$ git commit -m "your commit notes"`**
7. **`$ npm run build`** to launch the npm builder
  - Verify the npm app built - `** Done, without errors **` 
9. **`$ ionic build ios`** to build the Ionic app for iOS 
  - Verify the ionic app built correctly - `** BUILD SUCCEEDED **`
10.  **`$ ionic emulate ios`** to test the build in the emulator *
11.  Fix, add, or remove some more code to make it even more awesome (assumes no errors prevented the build)
12. **`$ git add --all`**
13. **`$ git commit -m "[] your commit notes"`**
14. **`$ gulp beep`** if it is a patch (ie `0.4.8`)
  - **`$ gulp boop`** if it is a minor release (ie `0.5.0`)
  - **`$ gulp bop`** if it is a major release (ie `1.0.0`)

> * To use Atom: 

> **`$ apm install ionic-preview ionic serve`**

> Then hit **`Cmd + Shift + P`** in `Atom` and use the command `Ionic: preview`
(note: if you don't see `Ionic: Preview` in the list you may need to restart atom)

> This will open a new pane with your app displayed in it.

> Use **`$ ionic serve -b`** to start the `livereload` service without opening a browser

---

![Now...](https://cdn.meme.am/instances/64721493.jpg)

## Continuous Integration
[Paste CI badge here (Travis, Codeship, etc)]

Now that the magic is happening in the background over at [Travis](https://travis-ci.com/[org]/[project]/) for automated tests, . By pushing to `test`, [Travis CI](https://travis-ci.com/[org]/[project]/) builds, tests and deploys to Fabric for `test` build. The same goes for the `production` branch.

> You will receive a notification if the build fails in Slack or email or both. We also suggest that you install one of the [Travis Browser extensions](https://docs.travis-ci.com/user/browser-extensions/).

#### Install MyTravis for notifications
Install the [MyTravis extension for Chrome](https://chrome.google.com/webstore/detail/my-travis/ddlafmkcenhiahiikbgjemcbdengmjbg) to receive browser and desktop notifications. Just copy your [Travis API key](#) into MyTravis and you'll start getting notifications from Chrome.


## Heroku Cloud Workflow (Admin)
1. `git push origin admin/v2/development` from admin/v2/development branch or merge a PR into that branch

## Heroku Cloud Workflow (API)
1. Create a PR from admin/v2/development targeting admin/v2/production
