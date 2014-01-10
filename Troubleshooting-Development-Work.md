This wiki page is meant as a holding place for troubleshooting your development work. If you run across a gotcha that you've managed to resolve, post the issue and how to address it here.

***

## Blank / Grey startup page in Chrome
### ## Symptoms: 
When opening index.html in Google Chrome, you're greeted with a grey blank screen. If you right-mouse click and select Inspect Element, you'll note that there are 3 security-related exceptions being thrown.

### Solutions:
* Open index.html in another browser -- Safari or Firefox, for example.
* Open Chrome with the flag "--allow-file-access-from-files". This can be done by right-mouse clicking on the Google Chrome icon (Windows) > selecting Properties > clicking the Shortcut tab > adding --allow-file-access-from-files to the Target field > clicking Apply > relaunching Chrome > re-opening index.html (or dragging index.html into the open Chrome browser window).