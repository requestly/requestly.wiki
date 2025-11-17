# Extension
Extension used combination of [Chrome DNR API](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) and custom code to provide the interception and mocking capabilities

# Desktop App
## [requestly-proxy](https://github.com/requestly/requestly-proxy)
requestly-proxy powers the interception and API request mocking capabilities in Requestly Desktop App.

It is initialized here: https://github.com/requestly/requestly-desktop-app/blob/master/src/renderer/actions/proxy/startProxyServer.ts

## RulesDataSource
Desktop App implements this common interface [IRulesDataSource](https://github.com/requestly/rq-proxy/blob/master/src/components/interfaces/rules-data-source.ts) like this [RulesDataSource](https://github.com/requestly/requestly-desktop-app/blob/master/src/renderer/lib/proxy-interface/rulesFetcher.js) which is responsible for fetching the User Rules

## Logs Sink
https://github.com/requestly/requestly-desktop-app/blob/master/src/renderer/lib/proxy-interface/loggerService.js#L88

