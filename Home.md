# Design Notes

## App Parameters
* _Normal Params_
* Title
  * Can contain replacement chars
* Introtext
  * Can contain replacement chars
* No Trials HTML
  * Can contain replacement chars
* Metadescription
  * Can contain replacement chars
* Listing Page Type 
  * One of `manual`, `disease`, `intervention`
* Query
  * This is a CTS query. Really only used for manual pages
* itemsPerPage 
  * Defaults to 25
* View Page Pretty Url base
  * this is /clinicaltrials/<NCI-ID>
* ctsApiBase
  * window.CDEConfig.ctsConfig.apiServer
* lookupApiBase
  * window.CDEConfig.ctsConfig.dynamicListingApi



## Handling Lookups
* Higher Order Component for Accessing the Lookup API

