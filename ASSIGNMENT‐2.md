## USAGE OF SPLUNK
Splunk is a powerful platform for searching, monitoring, and analyzing machine-generated data. It is widely used for log management, security information and event management (SIEM), and operational intelligence.
* Log Management:
-Centralized Logging: Collect and index log data from various sources across your infrastructure to provide a centralized view.
-Search and Analysis: Use Splunk's search language to query and analyze log data for troubleshooting, debugging, and performance monitoring.
* Security Information and Event Management (SIEM):
-Threat Detection: Monitor and correlate security events to detect and respond to potential security threats.
-Incident Investigation: Investigate security incidents by analyzing logs and events to understand the scope and impact of an incident.
* IT Operations and Monitoring:
-Performance Monitoring: Monitor the performance of applications, servers, and network devices to identify and troubleshoot issues.
-Alerting: Set up alerts based on predefined conditions to be notified of potential problems or anomalies in real-time.
* Application Management:
-Application Logs: Monitor and troubleshoot application logs to identify issues and optimize performance.
-Transaction Analysis: Analyze user transactions and interactions with applications to improve user experience.

## SIEM Tool Architecture:
* Forwarders: It collects the data from many sources and transmit it to Splunk 
* Indexers: Usually stores and index data for easy searching and monitoring.
* Search Head: It is a user interface for searching, visualizing, and analyzing data
* Splunk Apps and Add-ons: A plugin for a specific job can be introduced.
* Server for Deployment: Configurations and upgrades are managed across various Splunk instances.

## Advantages:
* It Enables real-time monitoring and analysis of machine-generated data.
* The distributed architecture allows horizontal scaling to handle increasing data volumes.
* It can add multiple Plug-ins so we can create our own customized dashboards
* Large community support and numerous pre-built apps and integrations.
* Search Capabilities is that it powerful search language (SPL) for complex queries and analytics.

## Disadvantages:
* Requires significant hardware resources, especially for large deployments
* There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches
* Licensing costs can be significant for large-scale deployments.
* Setting up and maintaining Splunk in a distributed environment can be complex.

## Features:
* Customized Dashboards: Enables creation of customizable visualizations and dashboards.
* Security and Compliance: Provides features for securing data and meeting compliance requirements.
* Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).
* Search Processing Language (SPL): Allows complex querying and analysis.

## Steps to install and configure splunk:

## 1.Start Installing Universal Forwarder in the system where you usually attack in my case i have done in kali linux

![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/e554ac14-b29c-4575-957e-3ef5a843ce1a)

## 2.Start with accepting license and set up username and Password for the setup

![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/2ca33f71-e222-42b8-9024-224956324c63)
 
![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/fecd3319-e986-49b2-89f3-bbf0315428cd)

## 3.Now Configure with 2 parameters to enable the usage. 
![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/d20fe4b0-b568-4c0f-bc07-1e81ff64f579)

## 4.Command to restart and monitor 
![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/2539698e-c253-4074-9cd8-7c478f636ee2)

![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/8c692a27-c7cc-4af5-9ebb-294b35e4f0f7)

After Installing setup with Username and Password in Splunk Enterprise, the installed splunk in the linux open and view.

![image](https://github.com/ddeepika42/CYBER_LAB_2/assets/59677495/9a85a97e-ec5c-467c-9d81-9097ec755e8b)






