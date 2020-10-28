# installation
You need to install two things to be able to access webpages via selenium in python: 
1. selenium library <br>
`!pip install selenium`
2. webdriver <br> 
A webdriver is an API whose functions let you control a browser (of your choice) through your code. Your choice of browser pins down the webdriver you would be using. 

## Webdriver installation
Your choice of browser pins down the webdriver you'll use. The two most popular drivers and instructions for installing them are as follows: <br>   
 
### chromedriver (Google Chrome) <br>
#### Method 1: Download and install via GUI <br>
- STEP 0: Check the version of Google Chrome on your device 
- STEP 1: From [here](https://chromedriver.chromium.org/), download chromedriver matching your browser's version
- STEP 2: Add the location where the chromedriver is downloaded to the $PATH using the following command in your terminal
`export PATH=$PATH:/path/to/the/chromedriver/file`

#### Method 2: Download and install via command line
<pre> pip install chromedriver_installer \ <br>
    --install-option='--chromedriver-version=x.xx' </pre>

### geckodriver (Firefox) 
#### Method 1: Download and install via GUI <br>
- STEP 0: Check the version of Firefox on your device 
- STEP 1: From [here](https://github.com/mozilla/geckodriver/releases), download geckodriver version compatible with the browser's version
- STEP 2: Add the location where the geckodriver is downloaded to the $PATH using the following command in your terminal
`export PATH=$PATH:/path/to/the/geckodriver/file`

#### Method 2: Download and install via command line
- STEP 0:<pre> pip install geckodriver-autoinstaller</pre> <br>
- STEP 1: In your python script, add the following at the beginning of the script: 
```
from selenium import webdriver
import geckodriver_autoinstaller
geckodriver_autoinstaller.install()
```

