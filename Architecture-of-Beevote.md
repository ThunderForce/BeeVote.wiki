# Architecture
The application is built on top of the Google App Engine infrastructure,
so that we don't have to mantain any servers and we can focus only on the application's development

The application code is developed in Python 2.7.8, a high-level open source
programming language capable of supporting different programming paradigms

Application data is stored using the High Replication Cloud Datastore
to have a high level of availability for reads and writes. Queries to this
database are made in GQL, a SQL-like language oriented to entities and keys

The session is automatically managed by Google App Engine by using Google account

We use Google Maps API to show the location of topics and proposals

The web page interactivity is achieved with jQuery, a fast and feature-rich
JavaScript library: this library let us write elaborate scripts with a limited number of rows,
allowing us to achieve complex results with minimal effort

The web page is themed with Bootstrap, a popular jQuery-dependant framework for developing
responsive applications on the web. The theme used is Material Design,
which let us use the new Google Material Design

The application is available at <https://beevote.appspot.com/>

## Try Beevote in local server

1- Install Google App Engine (GAE) local console with Python SDK <https://cloud.google.com/appengine/downloads>.
  
2- Download the zip file from Beevote repository on Github <https://github.com/thunderforce/beevote>.
  
3- Create a new project on GAE and link the zip content to the project.
  
4- Click on Browse button to run the application in localhost (default port :8080).