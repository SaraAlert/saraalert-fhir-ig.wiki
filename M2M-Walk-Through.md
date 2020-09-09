This page documents a set of steps to connect to a local version of the Sara Alert FHIR API using the M2M Authz workflow.

## Setup the Environment

1. Install Sara Alert following the [README](https://github.com/SaraAlert/SaraAlert/blob/master/README.md)

Basically clone the repo, run `bundle install` and `yarn install` and setup and configure a local MySQL database. Follow the steps in the [README](https://github.com/SaraAlert/SaraAlert/blob/master/README.md).

2. Start your MySQL database using `mysql.server start`. Optionally, connect to the database to query some of the tables as we go through the workflow using `mysql --user=disease_trakker`

## Create a JWK

3. For this tutorial, use https://mkjwk.org. Create a JWK with the following settings: Key Size `2048`, Key Use `Signature`, Algorithm `RS384`, Key ID `SHA-256`, Show X.509 `Yes`.

```
SCREEN SHOT PENDING
```

Copy all the fields:
- Public and Private Keypair
- Public and Private Keypair Set
- Public Key
- Private Key (X.509 PEM Format)
- Self-Signed Certificate
- Public Key (X.509 PEM Format)

## Register the JWK

4. Open the Rails console and manually register your JWK.

```
bundle exec rails console
Doorkeeper::Application.create(
name: 'myTestApp',
redirect_uri: 'urn:ietf:wg:oauth:2.0:oob',
scopes: 'system/*.*', 
jurisdiction_id: 1, 
public_key_set: {
    "keys": [
      <PUBLIC KEY GOES HERE>
    ]
}.deep_stringify_keys.to_yaml)
```