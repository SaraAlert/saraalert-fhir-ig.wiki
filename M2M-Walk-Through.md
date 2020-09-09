This page documents a set of steps to connect to a local version of the Sara Alert FHIR API using the M2M Authz workflow.

# Setup the Environment

1. Install Sara Alert following the [README](https://github.com/SaraAlert/SaraAlert/blob/master/README.md)

Basically clone the repo, run `bundle install` and `yarn install` and setup and configure a local MySQL database. Follow the steps in the [README](https://github.com/SaraAlert/SaraAlert/blob/master/README.md).

2. Start your MySQL database using `mysql.server start`. Optionally, connect to the database to query some of the tables as we go through the workflow using `mysql --user=disease_trakker`

# Create a JWK

1. For this tutorial, use https://mkjwk.org. Create a JWK with the following settings: Key Size `2048`, Key Use `Signature`, Algorithm `RS384`, Key ID `SHA-256`, Show X.509 `Yes`.

```
SCREEN SHOT PENDING
```