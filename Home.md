# SensLog
## Introduction
Sensor observations produced by external devices are processed by SensLog. SensLog is focused both on static monitoring devices and mobile devices with live tracking ability.
General tasks of SensLog can be summarized in several points:

1. Receive measured data either directly from sensor devices or indirectly from Front-End Elements;
2. Store sensor data properly in data model implemented in RDBMS;
3. Pre-process data for easier selecting if necessary;
4. Publish data through system of web-services to other Front-End Elements.

SensLog contains API in form of web-services in JSON language or in standardized form using OGC SOS version 1.0.0. Last version of API is following REST CRUD schema.

## Main Tasks
### Mobile sensors
The main task of SensLog for mobile devices is to determine positions of devices on the Earth in real time. Observed positions are primarily accepted directly from mobile devices, stored to RDBMS and processed to continuous trajectory of the device. Mobile devices can be equipped with any number of additional sensors e.g., temperature, light conditions, the state of the wearer units (for human e.g. cardiac pressure, for automobiles e.g. tire pressure etc.). These observations from additional sensors are being processed as same sensors observations from static sensors but are bound to positions where they were observed. Data from additional sensors can be publish by same proprietary API in JSON format or can be published data in standardized form.
### VGI data 
Module for collecting VGI data is newest part of SensLog. VGI module is able to store features containing point geometry, standard attributes and additional connected multimedia files. Web services for handling VGI data are described in separate chapter. VGI data are published both in JSON or GeoJSON format. 

## Visualization of data
Visualization of the sensor or processed data is granted to the Front-End elements mainly to the part that is responsible for map creation or chart visualization (e.g. Thematic Map Viewer, Map Creator). API of SensLog contains set of services with parameters to get specific subsets of stored data. This property enables creating of visualizations in various level of details.

## Structure diagram

## Dependencies
SensLog is mainly server-side application written in Java version 6 with several dependencies to external libraries:

* commons-io 1.3.2
* net.sf.json-lib.json-lib 2.3
* org.slf4j.slf4j-log4j12 1.4.2
* jfree.jfreechart 1.0.12
* postgresql 9.0
* net.sf.saxon.saxon 8.7
* com.sun.jersey.jersey-json 1.19.2
* com.sun.jersey.jersey-servlet 1.19.2
* com.sun.jersey.jersey-multipart 1.19.2
* org.apache.httpcomponents.httpclient 4.3.1

SensLog runs in Tomcat as web application and needs PostgreSQL with PostGIS installed on server.

## Database part
Database part of SensLog consists of data model and stored functions, procedures and triggers. Database model is implemented in PostgreSQL with PostGIS extension. Core data model is shown on following diagram.

[API](API) description


