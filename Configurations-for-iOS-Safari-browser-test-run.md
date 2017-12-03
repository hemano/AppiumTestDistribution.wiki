Now users will be able to run parallel tests on Safari across iOS devices and sequential tests on simulators.

Note: Parallel run on simulators is not possible temporarily because of a Safari Parallel Run Issue https://github.com/appium/appium/issues/9209


Xcode: Version 9.1 (9B55)

Configuration for real device:
```
  [
    {
      "iOS": {
        "platformName": "iOS",
        "browserName":"safari",
        "deviceName":"iPhone 6",
        "wdaLaunchTimeout": "80000",
        "wdaConnectionTimeout": "80000",
        "newCommandTimeout": "80000",
        "preventWDAAttachments": true,
        "clearSystemFiles": true,
        "shouldUseSingletonTestManager": false,
        "simpleIsVisibleCheck": true,
        "maxTypingFrequency": 10,
        "isHeadless": false,
        "fullReset": false,
        "wdaStartupRetries":2,
        "usePrebuiltWDA": true,
        "platformVersion": "11.1"
      }
    }
  ]
```
Configuration for Simulators:
```
  [ 
    {
      "iOS": {
        "platformName": "iOS",
        "browserName":"safari",
        "wdaLaunchTimeout": "80000",
        "wdaConnectionTimeout": "80000",
        "newCommandTimeout": "80000",
        "preventWDAAttachments": true,
        "clearSystemFiles": true,
        "shouldUseSingletonTestManager": false,
        "simpleIsVisibleCheck": true,
        "maxTypingFrequency": 10,
        "isHeadless": false,
        "fullReset": false,
        "wdaStartupRetries":2,
        "usePrebuiltWDA": true
      }
    },
    {
      "simulators": [
        {
          "deviceName": "iPhone 6",
          "OS": "11.1"
        }
      ]
    }
  ]
```
Note: Check the simulators version. The property "OS" should match else you might get the error
  java.lang.RuntimeException: Device Not found with deviceName-iPhone 6 osVersion-11.0 osType-iOS
