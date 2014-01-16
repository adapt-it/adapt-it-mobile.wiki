The adapt-it-mobile repository no longer contains the /platforms directory. There are a couple reasons for this:
- The PhoneGap Build service takes our repository and builds each supported platform, giving us a page to share the results and download it to out phones / tablets (complete with a QR code). PG build has a 15MB limit on the repository size, so the /platforms directory cannot be included in the repository.
- The adapt-it-mobile app can be run in a web browser without compiling the code locally. Just opening the index.html file on your machine in Safari or Firefox, most of the functionality should be similar to that on a phone or tablet. This can also be done through Brackets using the Live Preview button.

Having said that, there are some conditions where you would want to compile and test the code locally:

- To verify that a code change works properly on a given device
- To test the screen resolutions or on-screen keyboard interactions of a device

###Compiling the code locally
To compile the code locally, you will need to create the platform you want to test on. Perform the following steps to create the platform and compile the code locally:

1. Open up a command line window and CD into the adapt-it-mobile directory.

2. In the command line window, type `cordova platform create <platform>`, where <platform> is either ios, android, wp7 or wp8.

  - **Troubleshooting**: if you get an error about a missing .json file in a plugins directory, you'll need to create a subdirectory of adapt-it-mobile called "plugins" and retry step 2.

3. In the command line window, type `cordova build`. Without specifying a platform, the `cordova build` command will build all the local platforms created on your system.

Subsequent local builds do not need to create the platform; a simple CD into the adapt-it-mobile directory followed by a call to `cordova build` will rebuild the app.

