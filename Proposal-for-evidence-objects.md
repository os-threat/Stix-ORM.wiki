The following are extensions to the standard observed-data and sighting. 

# Event or Alarm


## Observed
* name: string the name of the alert
* log: string (optional) the content of the alert
* uuid: string (optional) the unique identifier in the origin system
* source: (optional) string the origin of the alarm for example McAfee SIEM v12.0
* product : string (optional) the product that detected as open vocab for example AV,EDR,IPS,SIEM etc
* format:string an open vocab with known formats like syslog,json,text,LEEF,CEEF etc

## Sighting
* name: string the name of the alert
* log: string (optional) the content of the alert
* uuid: string (optional) the unique identifier in the origin system
* source: (optional) string the origin of the alarm for example McAfee SIEM v12.0
* product : string (optional) the product that detected as open vocab for example AV,EDR,IPS,SIEM etc
* format:string an open vocab with known formats like syslog,json,text,LEEF,CEEF etc

# Context

## Observed
* method:string how the context was obtained: manual, automated, semi-automated

## Sighting
* method:string how the context was obtained: manual, automated, semi-automated

# ExclusionList

In this object the external_references will point to the external source of the list.

## Observed
* action: string an open vocabulary with allow,block (default)
## Sighting
* action: string an open vocabulary with allow,block (default)

# Enrichment

In this object the external_references will point to the external source of the information.

## Observed
* last_update: timestamp when the enrichment was pulled/extracted
## Sighting
* last_update: timestamp when the enrichment was pulled/extracted

# Hunt

The hunt will contain an external reference to the actual content.
The author should be represented by created_by_ref.

## Observed
* method:string how the hunt should be performed: manual, automated, semi-automated
* version:string the version of the playbook or script
* last_update: timestamp of the last version
* hash-256:string the sha256 hash of the playbook or similar
* platform:string where the hunt should be interpreted or performed for example Kestrel, CACAO

## Sighting
* method:string how the hunt should be performed: manual, automated, semi-automated
* version:string the version of the playbook or script
* hash-256:string the sha256 hash of the playbook or similar
* last_update: timestamp of the last version
* platform:string where the hunt should be interpreted or performed for example Kestrel, CACAO

# Pattern

The pattern will contain an external reference to the actual content.
The author should be represented by created_by_ref.

## Observed
* version:string
* last_update: timestamp of the last version
* pattern:string from a vocabulary (stix,PCRE,sigma,snort,suricata,yara,attckflow)
* payload:string if payload is simple or linked to external_reference
* valid_from: timestamp (optional)
* valid_until: timestamp (optional)
## Sighting
* version:string
* last_update: timestamp of the last version
* pattern:string from a vocabulary (stix,PCRE,sigma,snort,suricata,yara,attckflow)
* payload:string if payload is simple or linked to external_reference
* valid_from: timestamp (optional)
* valid_until: timestamp (optional)
