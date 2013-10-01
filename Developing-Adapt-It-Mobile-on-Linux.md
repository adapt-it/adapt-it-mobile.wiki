Basic steps to setting up your machine to develop Adapt It Mobile on Linux:

1. Open a Terminal window and type in the following commands to install the bulk of the tools you’ll need and clone the Adapt It Mobile source into the ~/projects directory (you can substitute another directory if desired):

`sudo apt-get update -y`

`sudo apt-get install git npm inkscape -y`

`sudo npm install -gf cordova i18next i18next-conv`

`sudo npm update`

`mkdir -p ~/projects`

`cd ~/projects`

`git clone https://github.com/eb1/adapt-it-mobile.git`

2. In that same Terminal window, check to see if there is a version of the Java developer kit (JDK) installed, and if so, what version:

`java -version`

3. If there is no Java installed or if it’s the older 1.6.x version (which is unfortunately the target for a lot of security exploits), you’ll want to install the newer 1.7.x version. In the Terminal window, type the following:

`sudo add-apt-repository ppa:webupd8team/java`

`sudo apt-get update`

`sudo apt-get purge oracle-java6-installer`

`sudo apt-get install oracle-java7-installer`

`sudo apt-get install openjdk-6-jdk`

`sudo update-java-alternatives -s java-7-oracle`

4. Back in the Terminal window, download and install the Android SDK:

`wget http://dl.google.com/android/android-sdk_r22.2.1-linux.tgz`

`cd ~`

`tar zxfp projects/android-sdk_r22.2.1-linux.tgz`

`cd ~/android-sdk-linux`

`tools/android update sdk --no-ui`

5. [Optional] Install Eclipse. In the Terminal window, type the following:

`sudo apt-get install eclipse`

6. [Optional] Schedule a cron job to regularly update the npm packages. These are not updated automatically, but a call to “npm update” will update them. Add this call to your daily cron tasks by doing the following:
a. In the Terminal window, type:

`crontab -e`

b. This will bring up a crontab file in your default editor. Add the following line to your crontab file, then save and exit:

`@daily npm update`
