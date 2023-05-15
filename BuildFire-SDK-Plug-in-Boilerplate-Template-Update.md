# Modern Plugin Template

|Created On|Developer|Email|
|:----------:|:---------:|:-----:|
|05/15/2023|Mahmoud AlSharif|malsahrif@madaincorp.com|

The current used plugin template hasn't been updated for quite a while, and the need is increasing to upgrade its packages and to introduce a new practices that will help the developer.  The goal here is to provide the plugin developer with the latest web technologies in order to develop and build plugins, in addition, to provide him with the most common used BuildFire services and components, in which will help in shipping faster and forcing a set of best practices to follow.  


## Structure Changes

### Adding a single sample Model
### Adding a single sample Repository
### Adding a new shared directory
### Adding widget/content/settings/design.controller.js
### Adding js directory
### Adding tests directory
### Adding templates directory
### Adding pages directory


## Bundling

### Upgrading to Webpack 5
### Upgrading babel-core
### Upgrading dev-server
### Adding webpack-bundle-analyzer
### Adding terser-webpack-plugin
### Adding duplicate-package-checker-webpack-plugin


## Development Tools
### ESLint (for code-quality concerns)
### Prettier (for code formatting concerns)

Update the JS interface to match changes made to iOS. For example, the exact same structure, with incompatible properties returned as null or empty strings. The plugin developers must be able to rely on consistent object structures across both platforms. The vast majority of effort will be spent here.

## BuildFire Services
### CSS Injection
### buildfire.deeplink.getData
### buildfire.deeplink.onUpdate
### buildfire.auth.onLogin
### buildfire.auth.onLogout
### syncing buildfire.messaging.onReceivedMessage
### reportAbuse
### handling of invisible buildfire.appearance.titlebar titlebar.isVisible
### handling of always visible buildfire.appearance.titlebar.show
### appearance.getAppTheme
### buildfire.getContext

## BuildFire Components
### Skeletons

## Other
### Forcing committing standards
### shared/authManager.js
### shared/analytics.js
### shared/navigation.js (this is in rateMe)
### js/router.js
### js/view.js
### sample widget hello world page structure
### adding state .js
### sample resources/layout png 
### updating plugin json
### maybe shared/config.js
### CSS injection
### language settings
### sharing

## BuildFire CLI Integration

## SDK Docs



## Modification History

|Date|Developer|Description|
|:--:|:-------:|:---------:|
|05/15/2023|Mahmoud AlSharif|Document Creation|




