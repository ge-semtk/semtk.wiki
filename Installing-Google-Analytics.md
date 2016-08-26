SPARQLgraph and SPARQLform are configured for logging such as [Google Analytics](https://analytics.google.com).

Use these steps to attach Google Analytics to your installation:
* Create a Google Analytics account
* Get your **Tracking ID** from Google
* Download [googleAnalyticsLogger.js](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/googleAnalyticsLogger.js)
* In googelAnalyticsLogger.js, replace **YOUR_GOOGLE_ANALYTICS_TRACKING_ID** with your tracking id from Google
* copy the file to your webapps, overwriting **sparqlForm/main-oss/KDLEasyLoggerConfig.js**
* copy the file to your webapps, overwriting **sparqlGraph/main-oss/KDLEasyLoggerConfigOss.js**

Reload your web page and Google Analytics will begin flowing.