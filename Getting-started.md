# Setting up Grafana 3.0 with Blueflood/Rackspace-metrics.

## Installation
* Follow the instructions mentioned on the [README.md](https://github.com/rackerlabs/blueflood-grafana) file of this repository.

## Configuring Grafana
* Go to URL of your Grafana server.
* Sign Up!
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/01_SignUp.png)

* Verify Blueflood datasource plugin is installed.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/02_Installed.png)

* Add new Organization.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/03_Organization.png)

* Add Blueflood as a Datasource (Give your Graphite-API URL) and test if it is working.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/04_AddDatasource.png)

* Add new Dashboard.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/05_NewDashboard.png)

* Select Blueflood datasource from dropdown. (BF can also be used for Annotations)
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/06_SelecetBFDatasource.png)

* Start playing with Metrics.
![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/07_PlayMetrics1.png)

![alt tag](https://raw.githubusercontent.com/goru97/images/master/Grafana_Graphite_API_Plugin/08_PlayMetrics2.png)