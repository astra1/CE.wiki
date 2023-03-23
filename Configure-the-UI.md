## Configurations
Here we will illustrate the types of configurations available for Paladin Cloud Community Edition and how it will impact the application.

### Required
* _Feature modules visibility:_ Each feature module can be configured to be displayed or hidden as needed.
```
featureModules: {
        COMPLIANCE_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        ASSETS_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        OMNI_SEARCH_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        TOOLS_MODULE: false, // Expected values: true || false. // By default this module is not shown as there is no content added for this
        ADMIN_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
    }
```
* _Cloud domains:_ Production, staging and dev environment domains can be configured here
```
domains: {
        PROD_BASE_URL: '', // Expected values: domain where the API is deployed, ex: http://pacbot.com/api here
        STG_BASE_URL: '', // Expected values: domain where the API is deployed, ex: http://stg.pacbot.com/api here
        DEV_BASE_URL: '' // Expected values: domain where the API is deployed, ex: http://dev.pacbot.com/api here
    }
```

### Optional
* _Google Analytics Key:_ Provide your measurement ID to use Google Analytics
```
gaKey: 'G-XXXXXXXXXX'
```
* _In App Notifications via AppSync:_
```js
notifications: {
    url: '', // Expected values: AppSync GraphQL endpoint URL, ex: https://<app-id>.appsync-api.<region>.amazonaws.com/graphql
    region: '', // Expected values: AWS AppSync region, ex: us-east-1
    apiKey: '', // Exptected values: AWS AppSync API key, ex: da2-xxxxxxxxxxxxxxxxxxxxxxxxxx
}
```
