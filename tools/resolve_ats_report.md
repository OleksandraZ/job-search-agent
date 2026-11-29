# ATS resolution report

- `config/companies.yaml` (fetched every run): 685
- `config/unresolved_companies.yaml` (not fetchable): 2019

## Fetchable, by vendor

- personio: 323
- ashby: 83
- greenhouse: 67
- workday: 50
- join: 49
- softgarden: 32
- smartrecruiters: 28
- recruitee: 19
- lever: 15
- workable: 10
- bamboohr: 5
- onlyfy: 4

## Not fetchable, by reason

- careers page has no supported ATS: 875
- no careers page found on the site: 605
- homepage blocks automated requests (HTTP 403): 89
- domain doesn't resolve (DNS) - site gone?: 89
- homepage TLS/SSL error: 81
- homepage unreachable (ConnectError): 36
- homepage returns HTTP 404: 33
- homepage timed out: 32
- rexx: no adapter yet: 19
- teamtailor: no adapter yet: 15
- careers page uses successfactors (no adapter yet): 15
- personio endpoint is gone (404): 11
- careers page uses notion (no adapter yet): 8
- careers page has JSON-LD JobPosting data (generic-adapter candidate): 8
- careers page uses hrworks (no adapter yet): 8
- careers page uses cornerstone (no adapter yet): 7
- homepage blocks automated requests (HTTP 429): 5
- homepage returns HTTP 503: 5
- homepage returns HTTP 500: 5
- homepage returns HTTP 522: 5
- careers page uses avature (no adapter yet): 5
- careers page uses factorial (no adapter yet): 5
- homepage returns HTTP 402: 4
- careers page uses zoho (no adapter yet): 4
- recruitee endpoint is gone (404): 3
- homepage blocks automated requests (HTTP 401): 3
- careers page uses talention (no adapter yet): 3
- careers page uses breezy (no adapter yet): 3
- careers page uses dvinci (no adapter yet): 3
- careers page uses bite (no adapter yet): 3
- careers page uses umantis (no adapter yet): 2
- smartrecruiters endpoint is gone (404): 2
- homepage unreachable (RemoteProtocolError): 2
- homepage returns HTTP 409: 2
- detection crashed - see the run log: 2
- careers page uses oracle (no adapter yet): 2
- lever endpoint is gone (404): 2
- softgarden endpoint is gone (404): 2
- greenhouse endpoint is gone (404): 2
- homepage returns HTTP 444: 1
- homepage returns HTTP 502: 1
- removed by hand 2026-10-23 - domain now redirects to a gambling shop (ecommercegenius.shop): 1
- homepage returns HTTP 525: 1
- careers page uses hibob (no adapter yet): 1
- careers page uses phenom (no adapter yet): 1
- careers page uses phenom, successfactors (no adapter yet): 1
- homepage returns HTTP 410: 1
- homepage returns HTTP 521: 1
- duplicate of CARSYNC (VISPIRON) - motum's site redirects to carsync.de; jobs fetched via JOIN vispiron-gmbh (checked by hand 2026-10-23): 1
- careers page uses notion, pinpoint (no adapter yet): 1
- careers page uses teamtailor (no adapter yet): 1
- homepage returns HTTP 405: 1
- removed by hand 2026-10-23 (not a fit): 1

## Moved to companies.yaml this run

(none)

## Moved to unresolved_companies.yaml this run

- Thoughtworks — greenhouse endpoint for 'thoughtworks' is gone (404) — https://www.thoughtworks.com/
- Devanthro — personio endpoint for 'devanthro' is gone (404) — https://www.devanthro.com/career/
- Tonic — lever endpoint for 'tonic' is gone (404) — https://tonic.com/
