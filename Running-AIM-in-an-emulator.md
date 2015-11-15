This topic contains some of the ways that you can test out adapt-it-mobile.

## Running in a web browser
To test out adapt-it-mobile in a browser, double-click on the file index.html, located in the folder adapt-it-mobile/www.

**Note**: If the file opens up the Chrome browser and you see a blank grey screen, you'll need to open the file up in another browser. Safari or FireFox will work fine.

## Live Preview in Brackets

Brackets has a "Live Preview" feature that will let you work in html / js / css files and see the results in a browser window that's synched with the code. To view the code in live preview mode:

1. Open the file index.html under adapt-it-mobile/www in the Brackets editor (i.e., select it in the left hand column so that it shows up as the active file being edited).

2. Click on the "lightning bolt" icon in the right hand column of the editor. You should see the web browser launch with the index.html page open. You can open up the www/res/css/styles.css file and the web browser will highlight the element you select in the Brackets editor.

**Notes**

- Live Preview did not work for me out of the box on a Linux port. I needed to install Chromium, and then Live Preview worked for me.
- If you see a blank grey screen... yes, you guessed it, Brackets uses Chrome / Chromium for live preview. You can try the flag listed in the [troubleshooting topic](https://github.com/adapt-it/adapt-it-mobile/wiki/Troubleshooting-Development-Work#blank--grey-startup-page-in-chrome); if that doesn't work, Live Preview might not be an option.
- (whm added14Nov2015) A work-around for a blank grey screen in Chrome / Chromium is to open a terminal and type: 'killall chrome'  and then try the Live Preview option from within Brackets. This worked for me on Linux.

## Running in an Emulator
Once you have compiled adapt-it-mobile locally (or have downloaded the app from the PhoneGap Build service), you can run the code in an emulator.

### Android

1. Make sure you have created at least one Android Virtual Device. This can be done in two ways:
  - from the AVD Manager UI: [Instructions](http://developer.android.com/tools/devices/managing-avds.html)
  - from the command line: [Instructions](http://developer.android.com/tools/devices/managing-avds-cmdline.html)
2. From the command line, CD into the adapt-it-mobile directory.
3. Enter in the following command: `cordova emulate android`.
4. (Optional) If you have several AVDs set up and you want to run in a particular one, first launch the AVD you want in the AVD Manager (select the AVD, then click the Start... button). Then open a new terminal window and do steps 2 and 3 above.

### iOS (command line)

1. From the command line, CD into the adapt-it-mobile directory.
2. If you haven't already done so, install the ios-sim module. Type the following command and press enter: `sudo npm install -g ios-sim`. (Also enter your password when prompted.)
3. Enter in the following command: `cordova prepare ios`.
4. Enter in the following command: `cordova emulate ios`.

### iOS (XCode)

1. In the Finder, navigate to the platforms/ios directory and open up the file  “adapt-it-mobile.xcodeproj”.
2. In the Xcode toolbar, note the scheme “Adapt It” is selected, and there are several simulator options:
  - iPhone Retina (3.5 inch)
  - iPhone Retina (4 inch)
  - iPhone Retina (4 inch / 64 bit)
  - iPad
  - iPad Retina
  - iPad Retina (64-bit)   
Select one of these simulators from the list.
3. Click the Play button in the toolbar (the right-pointing triangle) to compile and run the Adapt It Mobile application in the simulator.

