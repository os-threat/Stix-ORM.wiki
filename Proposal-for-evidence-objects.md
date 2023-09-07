The following are extensions to the standard observed-data and sighting. 

# Event or Alarm


## Observed
* name: string the name of the alert
* log: string the content of the alert
* uuid: string the unique identifier in the origin system
* source: string the origin of the alarm for example McAfee SIEM v12.0
* product:string the product that detected as open vocab for example AV,EDR,IPS,SIEM etc
* format:string an open vocab with known formats like syslog,json,text,LEEF,CEEF etc

## Sighting
* name: string the name of the alert
* log: string the content of the alert
* uuid: string the unique identifier in the origin system
* source: string the origin of the alarm for example McAfee SIEM v12.0
* product:string the product that detected as open vocab for example AV,EDR,IPS,SIEM etc
* format:string an open vocab with known formats like syslog,json,text,LEEF,CEEF etc

# Context

## Observed
* method:string how the context was obtained: manual vs automated

## Sighting
* method:string how the context was obtained: manual vs automated

# ExclusionList

In this object the external_references will point to the external source of the list.


## Observed
* action: string an open vocabulary with allow,block (default)
## Sighting
* action: string an open vocabulary with allow,block (default)

# Enrichment

## Observed

## Sighting


# Hunt

## Observed

## Sighting


# Pattern

## Observed

## Sighting

