# ATS resolution report

- `config/companies.yaml` (fetched every run): 686
- `config/unresolved_companies.yaml` (not fetchable): 2018

## Fetchable, by vendor

- personio: 321
- ashby: 85
- greenhouse: 67
- workday: 50
- join: 50
- softgarden: 32
- smartrecruiters: 28
- recruitee: 19
- lever: 14
- workable: 10
- bamboohr: 5
- onlyfy: 5

## Not fetchable, by reason

- careers page has no supported ATS: 883
- no careers page found on the site: 608
- domain doesn't resolve (DNS) - site gone?: 91
- homepage blocks automated requests (HTTP 403): 80
- homepage TLS/SSL error: 75
- homepage unreachable (ConnectError): 42
- homepage timed out: 33
- homepage returns HTTP 404: 32
- rexx: no adapter yet: 20
- teamtailor: no adapter yet: 15
- careers page uses successfactors (no adapter yet): 15
- personio endpoint is gone (404): 10
- careers page uses notion (no adapter yet): 8
- careers page uses cornerstone (no adapter yet): 7
- careers page uses hrworks (no adapter yet): 7
- careers page has JSON-LD JobPosting data (generic-adapter candidate): 6
- homepage blocks automated requests (HTTP 429): 5
- careers page uses phenom (no adapter yet): 5
- homepage returns HTTP 500: 5
- careers page uses factorial (no adapter yet): 5
- homepage returns HTTP 503: 4
- homepage returns HTTP 402: 4
- careers page uses avature (no adapter yet): 4
- careers page uses zoho (no adapter yet): 4
- recruitee endpoint is gone (404): 3
- homepage returns HTTP 522: 3
- careers page uses hibob (no adapter yet): 3
- careers page uses talention (no adapter yet): 3
- careers page uses breezy (no adapter yet): 3
- careers page uses oracle (no adapter yet): 3
- careers page uses dvinci (no adapter yet): 3
- careers page uses bite (no adapter yet): 3
- careers page uses umantis (no adapter yet): 2
- smartrecruiters endpoint is gone (404): 2
- homepage returns HTTP 409: 2
- detection crashed - see the run log: 2
- homepage blocks automated requests (HTTP 401): 2
- lever endpoint is gone (404): 2
- softgarden endpoint is gone (404): 2
- homepage unreachable (RemoteProtocolError): 1
- removed by hand 2026-10-23 - domain now redirects to a gambling shop (ecommercegenius.shop): 1
- homepage returns HTTP 525: 1
- careers page uses phenom, successfactors (no adapter yet): 1
- homepage unreachable (TooManyRedirects): 1
- homepage returns HTTP 410: 1
- duplicate of CARSYNC (VISPIRON) - motum's site redirects to carsync.de; jobs fetched via JOIN vispiron-gmbh (checked by hand 2026-10-23): 1
- greenhouse endpoint is gone (404): 1
- careers page uses notion, pinpoint (no adapter yet): 1
- careers page uses teamtailor (no adapter yet): 1
- homepage returns HTTP 405: 1
- removed by hand 2026-10-23 (not a fit): 1

## Moved to companies.yaml this run

- Autodesk — ashby:maintainx — https://www.autodesk.com/
- Aenova Group — onlyfy:aenova-group — https://www.aenova-group.com/
- SUSHI BIKES — join:sushi-bikes — https://www.sushi-bikes.com
- GetYourGuide — ashby:getyourguide — https://www.getyourguide.com
- STARK — greenhouse:skdse — https://stark-defence.com

## Moved to unresolved_companies.yaml this run

(none)
