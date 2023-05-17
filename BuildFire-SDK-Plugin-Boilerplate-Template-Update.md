# New BuildFire SDK Plugin Boilerplate Template

|Created On|Developer|Email|
|:----------:|:---------:|:-----:|
|05/15/2023|Mahmoud AlSharif|malsahrif@madaincorp.com|

## Overview

The need for updating the currently used plugin template has increased as many new technologies have emerged or changed. Over the time of developing and observing, a pattern of development behaviors has been noticed, and recently a set of BuildFire standards and best practices are being applied to almost every shipped plugin, also an overall understanding has evolved of how plugins structure should look like and which BuildFire services and/or components should be used in most use cases.

All things considered, a need for a batteries-included template has emerged that will introduce a wide range of features and tools that are ready to use out of the box, meaning that plugin developers don't have to spend as much time and effort setting up their development environment instead they can focus on building the plugin and take advantage of the many built-in features the template will provide.

Overall, the goal here is to help in shipping plugins faster, better development experience, and force a set of standards and best practices to follow.

***

## Template Core Changes

### A. Structure Changes

#### 1. New sample Data Model

Most plugin developers use a data access layer that mainly consists of a model (entity) and a repository, introducing this file would contribute to getting the developer familiar with the "BuildFire way", and developing faster for the experienced ones.

The following model includes all of the base attributes in addition to one method that would generate a data entity with BuildFire indexes.

`/src/models/PostModel.js`

    export default class PostModel {
      constructor(data = {}) {
        this.id = data.id || undefined;
        this.content = data.content || '';
        this.createdOn = data.createdOn || new Date();
        this.createdBy = data.createdBy || null;
        this.lastUpdatedOn = data.lastUpdatedOn || new Date();
        this.lastUpdatedBy = data.lastUpdatedBy || null;
        this.deletedOn = data.deletedOn || null;
        this.deletedBy = data.deletedBy || null;
        this.isActive = data.isActive || 1;
      }

      toJSON() {
        return {
          id: this.id,
          content: this.content,
          createdOn: this.createdOn,
          createdBy: this.createdBy,
          lastUpdatedOn: this.lastUpdatedOn,
          lastUpdatedBy: this.lastUpdatedBy,
          deletedOn: this.deletedOn,
          deletedBy: this.deletedBy,
          isActive: this.isActive,
          _buildfire: {
            index: {
              date1: this.createdOn,
            },
          },
        };
      }
    }



#### 2. A New sample repository file

The following sample repository file contains a complete CRUD methods reference that is ready to be used right away. 

`/src/repository/PostRepository.js`

    export default class PostRepository {
      /**
       * @readonly database collection name
       */
      static get TAG() {
        return 'posts';
      }
  
      /**
       * get posts collection
       * @returns {Promise}
       */
      static get() {
        
      }
      
      /**
       * update specific post
       * @param {Object} payload
       * @returns {Promise}
       */
      static update(payload) {
        
      }
    }

#### 3. New shared directory
`/src/shared/`

Having a redundant method or even a whole file is a common plugin developer mistake, many BuildFire services files such as LanguageManager, AuthManager, and AnalyticsManager are being used in multiple modules, this promotes using a tree-shakeable code.

#### 4. Encouraging modularity
* New `src/widget/services/` directory that should serve as a `controllers` layer and a middleware between the UI and DAL.
* New JS directory e.g: `src/widget/js/`

#### 5. Include the Tests directory and its dependencies
* Using Jasmine framework, will add its dependencies at `src/control/tests/lib/`
* Sample spec at `src/control/tests/spec/`

___
### B. Modernized Bundling System

#### 1- Webpack upgrading
Migrate the current Webpack into version 5.82.1, this would affect all of the used plugins in addition to `babel-core` and `dev-server` 

#### 2- Introduction of new plugins that will utilize the new Webpack, optimize the bundle size, analyze the bundle, and accelerate the building process, so far to this point -could have more- new plugins are the following: 
* [webpack-bundle-analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer)
* [terser-webpack-plugin](https://webpack.js.org/plugins/terser-webpack-plugin/#root)
* [duplicate-package-checker-webpack-plugin](https://github.com/darrenscerri/duplicate-package-checker-webpack-plugin)

### C. Development Tools (Optional)

The below tools would be ready to be used out of the box, their packages and config files will be included, however, they are optional and plugin developers can opt not to use them.

#### 1- ESLint

Should be used as the main linter tool for code quality concerns.

#### 2- Prettier

Should be used for code formatting concerns.

***
## BuildFire Related Services/Components/Customizations

### A. Core Services
#### 1- CSS Injection

The template should support CSS Injection by default with a minimal settings:

`plugin.json`

        "cssInjection": { 
          "enabled": true,
          "layouts": [ 
            {
                "name": "Layout 1",
                "imageUrl": "resources/layouts/layout-1.png",
                "cssPath": "widget/style/main.css"
            },
         ]
        }

`src/widget/index.html`

    <meta name="buildfire" content="enablePluginJsonLoad">

#### 2- Language Settings

### B. Code Blocks
#### 1- Deeplinking handlers:

    buildfire.deeplink.getData((deepLinkData) => {
      // handle deeplink init
    });
  
    buildfire.deeplink.onUpdate((deepLinkData) => {
      // handle deeplink update
    }, true);

#### 2- Last minute login handlers

    buildfire.auth.onLogin(AuthManager.onUserChange, true);
    buildfire.auth.onLogout(AuthManager.onUserChange, true);


#### 5- CP & Widget sync `buildfire.messaging.onReceivedMessage` and `buildfire.messaging.sendMessageToWidget`
#### 7- Storing app theme, `appearance.getAppTheme`
#### 8- Storing `buildfire.getContext`
#### 15- Sharing
#### 16- iPad CSS query selector
#### 17- CSS Safe area
#### 18- CDN Image helper
#### 14- plugin.json missing keys (such as keywords)

### C. Ready to be used services
#### 6- Adding state manager (state.js)
#### 10- AuthManager
#### 9- AnalyticsManager


### D. Resources
#### 13- sample resources/layout png

#### 11- Navigation: Router
#### 12- Navigation: ViewsManager
#### 13- Navigation: Templates directory
#### 14- Navigation: Pages directory



### Others
#### sample widget hello world page structure
#### maybe shared/config.js
#### Skeleton Design
#### bookmarking
#### Notes
#### Global Search (Search Engine)
#### reportAbuse

## BuildFire CLI Integration

Changes should be pushed to the current [webpackPluginTemplate](https://github.com/BuildFire/webpackPluginTemplate), old template can be accessed by specificing webpack@3

## SDK Docs

## Modification History

|Date|Developer|Description|
|:--:|:-------:|:---------:|
|05/15/2023|Mahmoud AlSharif|Document Creation|