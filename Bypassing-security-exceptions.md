
## Instructions for bypassing security exceptions
* [Google Chrome](#Google-Chrome)
* [Safari](#Safari)
* [Mozilla Firefox](#Mozilla-Firefox)


### Google Chrome

If you are using Insights in Chrome, open the gateway url (```https://machine_name.domain_name:port_number/api```) in a new tab. The following images show you the screens you might encounter. Example url: ```https://computer1.esri.com:9999/api```

**Screen 1:**<br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Chrome/chrome-1.png" alt="Your connection is not private" width="800"> <br/>

**Screen 2:**<br/>
Click on the **Advanced** button<br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Chrome/chrome-2.png" alt="Click on advanced" width="800"><br/>

Now, click somewhere on the page and then blindly type the word ```thisisunsafe```. This will instantly bypass the security exception and show you the content of the page. _Note: It won't get typed out anywhere on the screen_

You should see something like this:  ```{"version": "6.4.0"}```. Now, you can use this gateway url in your Insights application to connect to the kernel gateway.

### Safari

If you are using Insights in Safari, open the gateway url (```https://machine_name.domain_name:port_number/api```) in a new tab. The following images show you the screens you might encounter. Example url: ```https://computer1.esri.com:9999/api```

**Screen 1:**<br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Safari/safari-1.png" alt="This connection is not private" width="800"> <br/>

**Screen 2:**<br/>
Click on the **Show Details** button and click on **Visit this website** link <br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Safari/safari-2.png" alt="Click on show details" width="800"><br/>

**Screen 3:**<br/>
Click on the **Visit Website** button in the confirmation dialog<br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Safari/safari-3.png" alt="Click on visit website button" width="800"><br/>

**Screen 4:**<br/>
Enter the password to proceed<br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Safari/safari-4.png" alt="Enter password" width="800"><br/>

Now, the content of the page appears and you should see something like this:  ```{"version": "6.4.0"}```. Now, you can use this gateway url in your Insights application to connect to the kernel gateway.


### Mozilla Firefox

If you are using Insights in Firefox, open the gateway url (```https://machine_name.domain_name:port_number/api```) in a new tab. The following images show you the screens you might encounter. Example url: ```https://computer1.esri.com:9999/api```

**Screen 1:**<br/>
Click on the **Advanced** button <br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Firefox/firefox-1.png" alt="Potential security risk" width="800"> <br/>

**Screen 2:**<br/>
Click on the **Accept the Risk and Continue** button <br/>

<img src="https://github.com/Esri/insights-scripting-guide/blob/master/assets/Firefox/firefox-2.png" alt="Accept the risk and continue" width="800"><br/>

Now, the content of the page appears and you will see the version in the default JSON format. If you click on ```Raw Data```, you should see something like this:  ```{"version": "6.4.0"}```. Now, you can use this gateway url in your Insights application to connect to the kernel gateway.