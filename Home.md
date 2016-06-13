# Code is hosted in Github
- https://github.com/cafedavid/skills-matrix
- currently under my account, however, can be moved at any time
- if you create an account, i can add you as a collaborator and you can begin contributing (just let me know your username)
- there is an issue system built in, you can use it to keep track of tasking

#Code versioning is done via Git
- https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
- http://nvie.com/posts/a-successful-git-branching-model/
 - Currently two main branches (master, dev)

# Technologies
- Full Stack Javascript https://www.paypal-engineering.com/2013/11/22/node-js-at-paypal/
- Javascript ES6 - https://babeljs.io/docs/learn-es2015
- App Platform - Node.js - https://nodejs.org/en/
- App View - React.js https://facebook.github.io/react/
- App View Components - Material-UI http://www.material-ui.com
 - Based on Google Material Design Specs https://www.google.com/design/spec/material-design/introduction.html
- App State - Redux http://redux.js.org/docs/introduction/
- Data Tables - ag-grid https://www.ag-grid.com/
- Database - MongoDB https://www.mongodb.com/
- Database Schema - Mongoose http://mongoosejs.com/

# Code Style
- https://github.com/feross/standard

# Setting up Cloud 9
- https://c9.io/ free web based ide backed by a linux vm (docker)
- offers collaborative coding (e.g., google docs for coding)
- clone the github repo to automatically create an environment to get started

## Updating Node/NPM
We should keep our install of nodejs up-to-date. As of May 6, 2016, the latest version is `v6.1.0`.

```bash
nvm install v6.1.0
nvm alias default v6.1.0
```

## Install node modules
```bash
# From the base directory
npm install
```

## Install Webpack
```bash
npm install -g webpack
```

## Create a config file
```
// config.js
module.exports = {
  apiUri: 'https://skills-matrix-cafedavid.c9users.io/api',
  displayCapabilities: 'Capabilities',
  displayCapability: 'Capability',
  displaycapabilities: 'capabilities',
  displaycapability: 'capability',
  displayEmployee: 'Employee',
  displayEmployees: 'Employees',
  displayemployee: 'employee',
  displayemployees: 'employees',
  displayOrganization: 'Organization',
  displayOrganizations: 'Organizations',
  displayorganization: 'organization',
  displayorganizations: 'organizations',
  displaySkill: 'Skill',
  displaySkills: 'Skills',
  displayskill: 'skill',
  displayskills: 'skills',
  displayStrategies: 'Strategies',
  displaystrategies: 'strategies',
  displayStrategy: 'Strategy',
  displaystrategy: 'strategy',
  domain: 'skills-matrix-cafedavid.c9users.io',
  hotModuleReloadUri: 'skills-matrix-cafedavid.c9users.io',
  mongourl: 'mongodb://localhost:27017',
  port: process.env.PORT,
  protocol: 'https',
  sessionsecret: 'SECRETS'
}
```

* Run this:
```bash
npm run dev-server
```

## Having .jsx files open with JSX syntax highlighting
1. Open the Cloud9 menu in the top-left corner.
2. Click "Open Your User Settings".
3. Under the `ace` key, there should be another key that says `custom-types`. If not, create it.
4. Under the `custom-types` key, there should be a `json()` key.
5. Under the `json()` key, put this key/value pair `"jsx": "jsx"`.

It will look something this after the change:
```javascript
{
  // ...
  "ace": {
    // ...
    "custom-types": {
      // ...
      "json()" : {
        // ...
        "jsx": "jsx"
      }
    }
  }
}
```

## Configure Cloud9 to use VIM
```bash
git config --global core.editor vim
```