## Deployment Patterns

There are various configurations to choose from when planning a Jupyter Kernel Gateway with Insights.  It should be noted that some configurations may have tactical advantages over others.  Additionally, each configuration will offer different end user experiences and varying degrees of effort regarding setup and maintenance.

These conceptual diagrams were designed to help organizations visualize different kinds of Jupyter Kernel Gateway configurations next to different kinds of Insights deployments. 

### Insights Desktop and Kernel Gateway

![Insights Desktop and Kernel Gateway](https://github.com/Esri/insights-scripting-guide/blob/master/diagrams/jkg-desktop-diagram.png)


* This configuration entails low newtworking and firewall considerations
* Data files may live on personal computer or file server


### Insights in ArcGIS Enterprise and Kernel Gateway  

#### Dedicated

![Dedicated Kernel Gateway](https://github.com/Esri/insights-scripting-guide/blob/master/diagrams/jkg-dedicated-diagram.png)

* This configuration entails moderate networking and firewall considerations and skills
* Data files should live on file server or Kernel Gateway machine


#### Co-Located

![Co-Located Kernel Gateway](https://github.com/Esri/insights-scripting-guide/blob/master/diagrams/jkg-colocated-diagram.png)

* This configuration entails moderate networking and firewall considerations and skills
* Data files should live on file server or Kernel Gateway machine


#### Client Kernel Gateway System Design

![Client Kernel Gateway](https://github.com/Esri/insights-scripting-guide/blob/master/diagrams/jkg-client-diagram.png)

* This configuration entails moderate networking and firewall considerations and skills
* Data files may live on personal computer or file server



### Cloud Kernel Gateway 

* Data files may need to be accessible from the cloud
* This configuration entails advanced networking and firewall skills and considerations

![Cloud Kernel Gateway](https://github.com/Esri/insights-scripting-guide/blob/master/diagrams/jkg-cloud-diagram.png)
