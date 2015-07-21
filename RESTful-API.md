## Overview

Greengenes presently lacks a consistent interface for interacting with the central repository. The goal of this wiki page is to propose the creation of a basic RESTful interface that supports the following:

* retrieval of records by GG ID
* search for records over limited fields
* navigation of the taxonomic hierarchies (i.e., children-of, parent-of, ancestors-of)
* navigation of the OTU structure
* a mechanism to allow the community to propose taxonomic changes
* the ability to create and update records (with appropriate authorization)
* the ability to BLAST a sequence

The above will be supported through a series of RESTful endpoints which strive to be consistent with respect to HTTP headers, mediatypes and hypermedia. The implementation must be fully non-blocking and support pagination where appropriate. The implementation of this interface does not remove the benefit of providing bulk files to download.

## Endpoints

The following endpoints are proposed. All URIs are relative to `https://<hostname>/base/version` where the anticipated live URI for version 1.0 will be `https://api.microbio.me/greengenes/1.0`. All endpoints are expected to provide useful responses to `OPTIONS` and `HEAD`, and respond with an appropriate HTTP response code and error message when an invalid or erroneous request is made. All `GET` requests will be idempotent. 

| Request | URI | Comment |
|:---------:|----------|----------|
| GET | / | Get endpoint information |
| GET | /record{?page,per_page,sort,order,fields,release,fields,embed} | Retrieve all records |
| GET | /record{/id}{?release,fields,embed} | Retrieve a specific record |
| GET | /record{/id}/sequence{?release,fields} | Retrieve the sequences for a record |
| GET | /record{/id}/taxonomy{?release,fields} | Retrieve the taxonomies for a record |
| GET | /record{/id}/otu{?release,similarity} | Retrieve the OTU information for a record |
| GET | /record?q={query}{&page,per_page,sort,order,fields,release,embed} | Search for records |		
| POST | /record | Request a new GG ID |
| PUT | /record{/id} | Update an IDs record information |
| PUT | /record{/id}/taxonomy | Update an IDs taxonomy |
| PUT | /record{/id}/sequence | Update an IDs sequence |
| PUT | /record{/id}/otu | Update an IDs OTU association	 |	
| GET | /taxonomy | Retrieve all taxonomy information |
| GET | /taxonomy{/id} | Retrieve taxonomy information for an ID |
| GET | /taxonomy{/taxon} | Retrieve taxonomy information for a taxon |		
| POST | /taxonomy{/id}/suggest | Suggest a taxonomy for an ID |
| GET | /sequence | Retrieve all sequence information |
| GET | /sequence{/id}{?fields} | Retrieve sequence information for an ID |
| GET | /sequence?blast={sequence} | BLAST a sequence | 		
| GET | /otu | Retrieve all OTU information |
| GET | /otu{/id}{?release,similarity} | Retrieve OTU information for an ID |
| GET | /otu{/taxon}{?release,similarity,taxonomy} | Retrieve OTU information for a taxon |

## Responses

All responses will be derived from `Content-type: application/json; charset=utf-8`.

## nginx

nginx implements [ratelimits](http://nginx.org/en/docs/http/ngx_http_limit_req_module.html) as well as the ability to `gzip` `application/json` responses. These are server-side details, but just making note as these are important for the milestone but will (likely) not be part of the interface implementation. 

## User stories

The following are a set of user stories that motivate the proposed API:

* An administrator wants to add new records into Greengenes
* An administrator wants to update an existing Greengenes record with a new aligned sequence
* A user thinks the taxonomy for a given record is incorrect and wants to propose a change
* A developer wishes to build a user interface on top of the Greengenes repository
* A user observed an interesting Greengenes OTU and wants to know more about the record (e.g., author information, full sequence, etc)
* A user wants to know what other Greengenes records and taxonomies are affiliated with an OTU
* A user wants to know what Greengenes sequences are similar to a sequence of their own
* A developer wants to navigate the taxonomies associated with records
* A user wants to retrieve just the unaligned sequences for specific records
* A user wants to pull just the records associated with Greengenes 13_5, but is only interested in author information for the records
* A user wants to know if a given NCBI accession is represented
* A user wants a Greengenes record, and wants the sequence information embedded in the response