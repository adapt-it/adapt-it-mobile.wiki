Some basic steps for getting set up to develop Adapt It Mobile on a Windows machine. Note that the Android platform will be developed on Linux, just to keep things simpler...

1. Download and install node.js from: http://nodejs.org. 

2. Open a Command Line window and type in the following commands:

    `npm install -gf cordova i18next i18next-conv`

    `npm update -g`

3. Download and install GitHub for Windows from: https://github.com.

4. While on the https://github.com web page, sign up for an account on GitHub and log in.

5. Go to the github page for adapt-it-mobile: https://github.com/adapt-it/adapt-it-mobile. On that page, click on the Fork button. 

6. On the github web page for adapt-it-mobile, click on the Clone in Desktop button. Your browser should ask if you want to launch the GitHub app. Let it do so. Follow the prompts in the GitHub app to select a directory to store the copy of adapt-it-mobile.

7. Download and install the Windows Phone SDKs:

    Windows Phone 8 (requires Windows 8): http://www.microsoft.com/en-us/download/details.aspx?id=35471

    Windows Phone 10: https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk

8. [Optional] Download and install Inkscape from http://inkscape.org/

9. [Optional] Use the Windows Task Scheduler to regularly update the npm packages (cordova, i18next and i18next-conv). The following steps are for Windows 7, but other versions of Windows should be similar:

    a. Open the Task Scheduler by going to the Start Menu > Control Panel > System and Security > Administrative Tools > Task Scheduler.

    b. Select the Action > Create Basic Task command.

    c. In the Create Basic Task wizard, type in a name (“Update npm packages” for example) and click the Next button.

    d. In the Task Trigger step, select Daily and click the Next button.

    e. In the Daily step, just leave the defaults and click the Next button.

    f. In the Action step, select Start a program and click the Next button.

    g. In the Start a Program step, type the following in the Program/script field:

    `cmd.exe`

    h. In the Add Arguments field, type the following:

    `/C “npm update -g”`

    i. Click the Next button, and then the Finish button to close out the wizard.
