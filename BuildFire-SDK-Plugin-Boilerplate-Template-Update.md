# New BuildFire SDK Plugin Boilerplate Template

|Created On|Developer|Email|
|:----------:|:---------:|:-----:|
|05/15/2023|Mahmoud AlSharif|malsahrif@madaincorp.com|

## Overview

The need for updating the current used plugin template has increased as many new technologies have emerged or changed since its creation.  Over the time of development and observing, a pattern of development have been noticed, recently a set of BuildFire standards and best practices are being applied to almost every shipped plugin, also an overall understanding have been evolved on how plugins structure should look like and what BuildFire services/components must be used, 
thus a need for a batteries-included template has emerged that will introduce a wide range of features and tools that are ready to use out of the box, meaning that plugin developers don't have to spend as much time and effort setting up their development environment instead they can focus on building the plugin and take advantage of the many built-in features the template will provide.
Overall, the goal of this is to help in shipping plugins faster, better development experience and forcing a set of standards and best practices to follow.

## Template Core Changes

### A. Structure Changes

#### 1. New sample Data Model

Most plugins developers use a data access layer that mainly consists of a model (entity) and a repository, introducing this file would contribute to getting the developer familiar with the "BuildFire way", and developing faster for the experienced ones.  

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



#### 2. New sample repository file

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

Having a redundant method or even a whole file is a common developer mistake, many BuildFire services files such as LanguageManager, AuthManager, and AnalyticsManager are being used in multiple modules, therefore a shared tree shakeable directory is a good practice.

#### 4. Encouraging modularity
* New empty controllers files for each module e.g: `src/widget/widget.controller.js`
* New JS directory e.g: `src/widget/js/`

#### 5. Include the Tests directory and its dependencies
* Library dependencies `src/control/tests/lib/`
* Sample spec `src/control/tests/spec/`

#### 6. New templates directory
#### 7. New pages directory


### B. Modernized Bundling System

#### 1- Webpack upgrading

Migrate current Webpack into version 5.82.1, this would affect all of the used plugins in addition to `babel-core` and `dev-server` 
#### 2- Introducing new plugins Adding webpack-bundle-analyzer
#### Adding terser-webpack-plugin
#### Adding duplicate-package-checker-webpack-plugin


### Development Tools
#### ESLint (for code-quality concerns)
#### Prettier (for code formatting concerns)

Update the JS interface to match changes made to iOS. For example, the exact same structure, with incompatible properties returned as null or empty strings. The plugin developers must be able to rely on consistent object structures across both platforms. The vast majority of effort will be spent here.

## Include BuildFire Services / Components

### Services
#### CSS Injection
#### buildfire.deeplink.getData
#### buildfire.deeplink.onUpdate
#### buildfire.auth.onLogin
#### buildfire.auth.onLogout
#### syncing buildfire.messaging.onReceivedMessage
#### reportAbuse
#### handling of invisible buildfire.appearance.titlebar titlebar.isVisible
#### handling of always visible buildfire.appearance.titlebar.show
#### appearance.getAppTheme
#### buildfire.getContext

### Components
#### Skeletons

### Other
#### Forcing committing standards
#### shared/authManager.js
#### shared/analytics.js
#### shared/navigation.js (this is in rateMe)
#### js/router.js
#### js/view.js
#### sample widget hello world page structure
#### adding state .js
#### sample resources/layout png
#### updating plugin json
#### maybe shared/config.js
#### CSS injection
#### language settings
#### sharing
#### Skeleton Design
#### iPad CSS query selector
#### bookmarking
#### Notes
#### Global Search (Search Engine)
#### CDN Image
#### CSS minification

## BuildFire CLI Integration

## SDK Docs

## Modification History

|Date|Developer|Description|
|:--:|:-------:|:---------:|
|05/15/2023|Mahmoud AlSharif|Document Creation|
