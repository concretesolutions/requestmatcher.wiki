# Android and tests

The Android platform is traditionally very hard to test. Since the environment in which we code is a different OS than the one our application will run, traditional testing practices does not apply very well to Android development. So, the approaches we have are the following:

1. Deploy the application we want to test and send "commands" to it as if it were an user
2. Make a clone of the environment that runs under the same environment we code

## Instrumentation tests 

The platform has always provided the first approach with the name "intrumentation tests". Those "commands" are run by an instrumentation framework. You have classes like `android.test.ActivityInstrumentationTestCase2` or `android.test.InstrumentationTestCase`. These provide the base API for creating tests with instrumentation commands.

When you run these tests it is important to know that in reality you are deploying two applications: your real application and the test application. The later is the code you put under androidTest folder. These are whole APKs and not only the test classes. That means they have resources, AndroidManifest.xml, assets and classes.dex in them. 

Nowadays, Google does not advise us to use the `android.test` package directly but rather the support test libraries. They contain several enhancements over the normal package including a more recent compatibility with the JUnit 4 testing Java library. This also brings `android.support.test.InstrumentationRegistry` whcich is a facility class to access the instrumentation context. The methods there, though, may seem a bit odd at first. 

In `android.support.test.InstrumentationRegistry` we have:

- `getContext()`: contrary to what it might seem, this is not the main application context. This is the test application context. Through it we can access the assets, resources and etc of the test application.