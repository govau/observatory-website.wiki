## Getting started

- [Github](#Github)
- [Cloud.gov.au](#cloudgovau)
- [AWS](#aws)

### Github
All code is stored in either the [govau](https://github.com/govau) or [ausdto](https://github.com/ausDto) organisation. To request access to these organisations, contact support@cloud.gov.au and send them your github username.


### Cloud.gov.au

All of our web products are stored on cloud.gov.au, which is built upon cloud foundry. 

To get access to cloud.gov.au send the following email to support@cloud.gov.au

```
G`Day cloud.gov.au team

Could you please create a cloud.gov.au account for me?

email: <your email here>
Mobile number: <your mobile number here>

Regards,

Jane Doe
<your team name here>
```

You can [read more on cloud.gov.au](https://docs.cloud.gov.au/) on their website.


***

### AWS

Email support@cloud.gov.au for access to AWS, with the role of `datagovau-support`. This is used to do maintenance work on data.gov.au/data

<br>

## Data responsibility at Observatory
	• Google Analytics data for whole of Government
	• Government organisations data published on data.gov.au
	• Geo dataset published on nationalmap.gov.au
	• Other varied data sources, data pipelines outputs in Google Cloud Storage


## Data store at Observatory
	• The Google Analytics data is ingested in cloud data warehouse hosted on Google Cloud Platform BigQuery service.
	• Data on data.gov.au is hosted using CKAN
	• Geo dataset on nationalmap.gov.au is hosted on MAGDA platform which is maintained by Geoscience Australia.

## Data Tools

### Airflow
Tool to develop data pipeline using python

### Google cloud
### BigQuery
Data warehouse to store and process large volume of data for analytics

Access to BigQuery
<br>	• Request Business Service Team (BST) to create @digital.gov.au account
<br>	• Request product manager/data engineer to grant permissions for BigQuery 

Access to Google Cloud Storage
<br>	• Request Business Service Team (BST) to create @digital.gov.au account
<br>	• Request product manager/data engineer to grant permissions for Google Cloud Storage

### SQL
BigQuery SQL to extract semi-structure data

### Python
Data translation and formatting

### Data Studio
Google’s visualisation tool to produce data reports

### PowerBI
Data Visualisation tool to produce data reports using advance scripting machine learning tools

### Github Repository for publishing data scripts

The data scripts developed in SQL and Python are available in following Github repository.  The scripts are used to build data pipelines. 
<br>	• [Galileo repository](https://github.com/govau/GAlileo.git)
<br>	• [Observatory Service](https://github.com/AusDTO/observatory-app.git) – the details of [data scripts](https://github.com/AusDTO/observatory-app/tree/master/bq_scripts) can be found in documentation guide.


## Integrated Development Environment (IDE)

### Visual Studio
Editor SQL and Python scripts integrated with github

### Pycharm community edition
Limited function for code editing

### BigQuery SQL web editor
SQL code parsing for syntax and executing code

***
