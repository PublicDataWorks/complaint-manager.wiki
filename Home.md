## Description of Current Work
Complaint Manager is a case management platform that allows users to log complaints, create letters to institutions or people involved in the case, monitor and track complaints. 

## Account Overview
https://docs.google.com/presentation/d/1QxPdeBtXrk9kaiZVBaL92md8hYBrUfdg6to58FBWSQg/edit?usp=sharing

## How to report an issue?
1. Fill out this[ Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdtuWCgQs9KRg9aE-tJwhbUEWYuIV_EclOW6LxEGk6IeWl0sg/viewform?usp=pp_url) with the description of the issue and all details you can provide. 

2. Follow up with the following people on your request:

Bridget Sheerin  <[bsheerin@thoughtworks.com](mailto:bsheerin@thoughtworks.com)>
Renata Gusmao <[renata.gusmao@thoughtworks.com](mailto:renata.gusmao@thoughtworks.com)>
Rajiv (Public Dataworks)  <[rajiv@publicdata.works](mailto:rajiv@publicdata.works)> 

## Links

NOIPM:
Prod:  https://noipm-production.herokuapp.com/
CI: https://noipm-ci.herokuapp.com/ 
Staging:  https://noipm-staging.herokuapp.com/

HCSOC:
Prod: https://hcsoc-data.hawaii.gov/ 
Staging: https://hcsoc-staging-0171a859e889.herokuapp.com/
CI: https://hcsoc-ci-b16ff838b089.herokuapp.com/

## Services needed and costs
Q: What are the services / applications / integrations needed to keep the Complaint Manager running? What are their cost?

A: See the list [here](https://docs.google.com/spreadsheets/d/1lCkhywTRUDPaSaSRQoeN_6qlN8iUV43x40Fy1gNxK0U/edit?gid=0#gid=0) for Production Environment and this list [here ](https://docs.google.com/spreadsheets/d/1b3xfCPVnyskRk_LODXnw4tXdWemlU93mQ35rpQ3DcUI/edit?gid=0#gid=0)for lower level environments .

## User management / Auth0 / Okta
Q: What is Auth0 and why do I need it?

A: Auth0 is a third-party service that provides authentication for  the different environments, including the local environment and testing. Contributors will receive an Auth0 invite to set up an account, which will give them access to local and CI environments. You will use these credentials to log in and local and CI environments. They must also be set as your local machine's environment variables (see above). Separate credentials are required for each (local + CI, staging, and production) environment.

Q: How do I add / remove a user on Okta/ Auth0?
A: Please see instructions on the respective links:[ Auth0](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/auth0?authuser=0) /   [Okta](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/okta?authuser=0)

Q: What are the roles we support in Auth0 and Okta?
A: Please see instructions on the respective links: [Auth0](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/auth0?authuser=0) /   [Okta](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/okta?authuser=0)

## ADRs
https://publicdataworks.github.io/complaint-manager/architecture-decision-records/architecture-decision-records.html


