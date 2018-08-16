> ##### ⚠️ We could use your help!  
> If you'd like to help define a good set of conventions around browser and device support, please feel free to [checkout our issue on it](https://github.com/ProjectEvergreen/project-evergreen/issues/3) and let us know your thoughts!  
>
> We appreciate all contributions!  🙏

TODO - https://github.com/ProjectEvergreen/project-evergreen/issues/3

## Matrix
// TODO

## Defining Your User Base
As the spirit of Project Evergreen would imply, the natural target demographic is that of users of evergreen browsers, which admittedly does provide an advantage not always available.

> :emoji:  Although narrow, the focus we feel is best spent on providing a baseline reference point combined with exposition on tooling, as well as links to addiitonal resources for helping to fill in any gaps needed for supporting a wider demographics.  

## Browser Compatibility
Since Project Evergreen is ES2015+ "compliant" and aims to support as much of the modern web development experience as possible (like Web Components), one of our main constraints is on support for the various parts of the webcomponent spec.  

From [webcomponents.org](https://www.webcomponents.org/), as of 8/11/2018, this is the current support matrix for Web Components.
![Support Matrix](./images/web-components-support-matrix.png)

> :emoji: For our purposes, we definitely don't want to lose support for Firefox and Edge, so it looks like we'll be needing some polfyills anyway which should, incidently, net us some Internet Explorer users in the process.  :fingerscrossed:

## Tooling
### Language Support ([Babel]())
While evergreen browsers today support a wide ranger of modern ES2015+ JavaScript syntax features, knowing which browsers support which features can be hard to keep track of.  Ideally, we would want to avoid transpiling at all if the browser's we're targetting already support the JavaScript we're writing.

The below configuration supports the following browsers by defining a browser support list with [Browserlist](https://github.com/browserslist/browserslist).
> [`@babel/preset-env`]() is a **Babel** preset powered by data from [CanIUse.com](), and can be included as part of any modern build chain, like [**webpack**]().

#### Install Babel
```shell
$ yarn add @babel/core @babel/cli @babel/preset-env --dev
# or
$ npm install @babel/core @babel/cli @babel/preset-env --save-dev
```

#### _.babelrc_
```json
{
  "preset": [
    ["@babel/preset-env"], {
      "targets": {
        "esmodules": true
      }
    }
  ]
}
```

#### _.browserlistrc_
```json
Last 2 versions
IE 11
```

### Polyfills
To start the decision making process

## Additional Context
> I wanted to include this, but felt it was too much to have as the start of the guide.  It hopefully provides some helpful background context.

#### A bit of a ramble...
Approaching browser and device support can be a tricky balancing act, especially in the context of developing for the web platform.  In the ES5 days, the limitation was most often imposed by the support of the particular frontend library or framework you used.  Incredible projects like jQuery meant we didn't have to worry too much about cross-browser support.  With the advent of ES2015+, the barrier to at least _writing_ modern code has been greatly reduced.

However, with the rapid improvements to performance and language support in browsers and devices being made as of late, there is often less of a need to have as much pre-processing of ES2015+ code anymore.  This is a little different for Web Components though, as Babel is mainly concerned with syntax, and Web Components require polyfilling of certain browser APIs themselves.

Of course, the complexity of all this only has to be as complex as the users you actually need to support.  It's important to understand the users you have / want to support and understand what the costs are for maintaining certain user demographics.  

#### Just get to the point
It's for this reason that a comprehensive guide on supporting all types of browsers and devices would not be feasible or maintainable.  

It all depends on:
- The browser APIs you want to use (Web Component related APIs in our case)
- JavaScript language features you want to use (the "standard" lib, e.g. `fetch`, `class`, `import` / `export`, `Promise`, new `Array` methods, etc)
- The % of browsers that above mix captures
- Current user demograhipcs / statistics
- The priority of certain user features for needing to have a certain % support across _all_ browsers and devices.


That's a lot to take in, so don't feel overwhelmed.  This guide will hopefully help make the decision process a little easier for you, as I have approached it for Project Evergreen.