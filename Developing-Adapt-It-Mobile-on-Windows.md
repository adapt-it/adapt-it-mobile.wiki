Some basic steps for getting set up to develop Adapt It Mobile on a Windows machine. Note that the numbering is a little off in the markdown...

1. Download and install node.js from: http://nodejs.org. 

2. Open a Command Line window and type in the following commands:

    `npm install -gf cordova i18next i18next-conv`

    `npm update`

3. In that same Command Line window, check to see if there is a version of the Java developer kit (JDK) installed, and if so, what version:

    `java -version`

4. If there is no Java installed or if it’s the older 1.6.x version (which is unfortunately the target for a lot of security exploits), you’ll want to install the newer 1.7.x version. Download and install the Java JDK (not the JRE) from: http://www.oracle.com/technetwork/java/javase/downloads/index.html

5. Download and install GitHub for Windows from: https://github.com.

6. While on the https://github.com web page, sign up for an account on GitHub and log in.

7. Go to the github page for adapt-it-mobile: https://github.com/eb1/adapt-it-mobile. On that page, click on the Fork button. 

8. On the github web page for adapt-it-mobile, click on the Clone in Desktop button. Your browser should ask if you want to launch the GitHub app. Let it do so. Follow the prompts in the GitHub app to select a directory to store the copy of adapt-it-mobile.

9. Download and install the Android SDK from: https://developer.android.com/sdk/index.html.

10. Download and install the Windows Phone SDKs:

    * Windows Phone 7: http://www.microsoft.com/en-us/download/details.aspx?id=27570

    * Windows Phone 8 (requires Windows 8): http://www.microsoft.com/en-us/download/details.aspx?id=35471

11. [Optional] Download and install Inkscape from http://inkscape.org/

12. [Optional] Use the Windows Task Scheduler to regularly update the npm packages (cordova, i18next and i18next-conv). The following steps are for Windows 7, but other versions of Windows should be similar:

    a. Open the Task Scheduler by going to the Start Menu > Control Panel > System and Security > Administrative Tools > Task Scheduler.

    b. Select the Action > Create Basic Task command.

    c. In the Create Basic Task wizard, type in a name (“Update npm packages” for example) and click the Next button.

    d. In the Task Trigger step, select Daily and click the Next button.

    e. In the Daily step, just leave the defaults and click the Next button.

    f. In the Action step, select Start a program and click the Next button.

    g. In the Start a Program step, type the following in the Program/script field:

    `cmd.exe`

    h. In the Add Arguments field, type the following:

    `/C “npm update”`

    i. Click the Next button, and then the Finish button to close out the wizard.
