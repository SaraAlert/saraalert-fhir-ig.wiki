This page documents a set of steps to connect to a local version of the Sara Alert FHIR API using the SMART on FHIR Backend Services Workflow as described in the Sara Alert API documentation.

## Setup the Environment

1. Clone and run Sara Alert following the steps in the [README](https://github.com/SaraAlert/SaraAlert/blob/master/README.md) for local setup. Make sure to have the database, Redis, and Sidekiq running for the full experience. At a minimum, the database and Redis need to be running.

2. Optionally, connect to the database to query some of the tables as we go through the workflow using `mysql --user=disease_trakker`

## Create a JWK (JSON Web Key)

3. For this tutorial, use https://mkjwk.org. Create a JWK with the following settings: Key Size `2048`, Key Use `Signature`, Algorithm `RS384`, Key ID `SHA-256`, Show X.509 `Yes`. Click the "Generate" button.

![mkjwk example](https://github.com/SaraAlert/saraalert-fhir-ig/blob/master/wiki/mkjwk.png)

Either keep this tool open with the generated values or save off all of the displayed values somewhere:
- Public and Private Keypair
- Public and Private Keypair Set
- Public Key
- Private Key (X.509 PEM Format)
- Self-Signed Certificate
- Public Key (X.509 PEM Format)

## Register a New API Client Application
4. Open the Rails console and create a new "shadow user" to be used by this new application when creating/updating records. 
```
bundle exec rails console # open Rails console
User.create!(email: "test@example.com", password: User.rand_gen, jurisdiction: Jurisdiction.find_by(id: 1), force_password_change: false, api_enabled: true)
```

5. In the Rails console, create a new Doorkeeper OAuth application. The formal process for this registration requires admins to be sent the JWKS (JSON Web Key Set), desired jurisdiction, and email for associated user, and admins would then provide the generated client ID. Since this is just for local testing, the client ID is being sent manually and we assume an associated jurisdiction. 

The "public key" obtained in Step 2 is what will be used to populate the <PUBLIC_KEY> in this step.


```
bundle exec rails console # Open Rails console
Doorkeeper::Application.create(
  name: 'myTestApp',
  uid: 'myTestApp',
  redirect_uri: 'urn:ietf:wg:oauth:2.0:oob',
  scopes: 'system/Patient.* system/Observation.read system/QuestionnaireResponse.read', 
  jurisdiction_id: 1, 
  user_id: <USER_ID>, # where <USER_ID> is replaced with the idea of the user created in Step 4 (user.id)
  public_key_set: { "keys": [ <PUBLIC_KEY> ] }.deep_stringify_keys.to_yaml)
```

6. OPTIONAL: Verify the application was properly registered by querying the database.

```
mysql> select * from oauth_applications;
+----+-----------+--------------------+-----------------------+--------------------------------+-----------------------------------+--------------+----------------------------+----------------------------+---------------------+-----------------+
| id | name      | uid                | secret                | redirect_uri                   | scopes                            | confidential | created_at                 | updated_at                 | public_key_set      | jurisdiction_id |
+----+-----------+--------------------+-----------------------+--------------------------------+-----------------------------------+--------------+----------------------------+----------------------------+---------------------+-----------------+
|  1 | demo      | demo-oauth-app-uid | demo-oauth-app-secret | http://localhost:4000/redirect | user/Patient.*                    |            1 | 2020-06-02 13:22:47.550013 | 2020-06-02 13:22:47.550013 | NULL                |            NULL |
|    |           |                    |                       |                                | user/Observation.read             |              |                            |                            |                     |                 |
|    |           |                    |                       |                                | user/QuestionnaireResponse.read   |              |                            |                            |                     |                 |
|  4 | myTestApp | myTestApp          | <ABRIDGED>            | urn:ietf:wg:oauth:2.0:oob      | system/Patient.*                  |            1 | 2020-09-08 20:15:11.183139 | 2020-09-08 20:15:11.183139 | ---keys: <ABRIDGED> |               1 |
|    |           |                    |                       |                                | system/Observation.read           |              |                            |                            |                     |                 |
|    |           |                    |                       |                                | system/QuestionnaireResponse.read |              |                            |                            |                     |                 |
+----+-----------+--------------------+-----------------------+--------------------------------+-----------------------------------+--------------+----------------------------+----------------------------+---------------------+-----------------+
2 rows in set (0.00 sec)

```

## Request Access Token: Create a Signed JWT

6. We need a signed JWT to request an access token. In the tutorial use https://jwt.io/#debugger-io

In the `Decoded` section, enter the following `HEADER`:

```json
{
  "alg":"RS384",
  "kid":"<KID FROM PUBLIC KEY>",
  "typ":"JWT"
}
```

In the `PAYLOAD` section enter:

```
{
  "iss":"myTestApp",
  "sub":"myTestApp",
  "aud":"http://localhost:3000/oauth/token",
  "exp":1599600491, //make sure this time is in the future otherwise you will see a SignatureExpired error.
  "jti":1599600191
}
```

![jwt.io example](https://github.com/SaraAlert/saraalert-fhir-ig/blob/master/wiki/jwtio.png)

Set the `"exp"` field to be 5 minutes in the future (this is time in seconds since 1 Jan 1970), and set the `"jti"` to be random non-repeating number.

In the `VERIFY SIGNATURE` field, enter your `PUBLIC KEY` and `PRIVATE KEY` from the `Public Key (X.509 PEM Format)` and `Private Key (X.509 PEM Format)` fields that you generated in Step #3.

Copy the JWT from the `Encoded` field. It should look garbled like this:

```
eyJhbGciOiJSUzM4NCIsImtpZCI6IjNpYlRWLUk0NFppNExza3hIellYeHpVNWpfNThqX0NxRzJiY3lKT0Z1bnciLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJteVRlc3RBcHAiLCJzdWIiOiJteVRlc3RBcHAiLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjMwMDAvb2F1dGgvdG9rZW4iLCJleHAiOjE1OTk2MDA0OTEsImp0aSI6MTU5OTYwMDE5MX0.OljK-13DGC6RvpHTgCFG0FgyFsEAlwcWIA8AEtzr_LrMJ8cTCWUYuLWNBR6TL6fiFIeW5vDJJdQ8zDUZC_rOMN-U-_oIulWNTWzEib3re0-ST8s3d1QFaZwgsa53C7m7WKUNvdEoKl5VA-YUjxayKQ3xbjUqR1aTy5IVkWeFi3iV0s1S53I6ZdpmiKP5MgCkXnLlWHehg10k4Ro571iOd54cphsrDueiCQBF7P88CoWsrV3uUhFnFSBR53JHWzYDX3-LYVDf1VJB_N8h_maD81MMbmGP7QucsXipQvsAA6G9ZfFzj9trvhRpI-Pk47G7aCca1raGMUja8AySybD0ng
```

We are going to use your JWT in the next step, Request an Access Token.

## Request an Access Token: Build Request

7. Using Postman, curl, or whatever HTTP library you like request an Access Token...

REQUEST
```
curl --location --request POST 'http://localhost:3000/oauth/token' \
     --header 'Content-Type: application/x-www-form-urlencoded' \
     --data-urlencode 'scope=system/Patient.* system/Observation.read system/QuestionnaireResponse.read' \
     --data-urlencode 'grant_type=client_credentials' \
     --data-urlencode 'client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer' \
     --data-urlencode 'client_assertion=<JWT FROM STEP 6>' \
     --data-urlencode 'client_id=myTestApp'
```
Make sure you use the proper `client_id` and `scope` that you registered in previous steps.

RESPONSE
```
{
    "access_token": "fXHoedJMq-mdf8cqQvw5a4AY7SOb92McbJvDzNSP5q4",
    "token_type": "Bearer",
    "expires_in": 7200,
    "scope": "system/Patient.* system/Observation.read system/QuestionnaireResponse.read",
    "created_at": 1599601092
}
```
We are going to use the `"access_token"` value in API requests.

## FHIR Requests

8. Using Postman, curl, or whatever HTTP library you like request some FHIR Resources...

REQUEST
```
curl  --location --request GET 'http://localhost:3000/fhir/r4/Patient/1' \
      --header 'Accept: application/fhir+json' \
      --header 'Authorization: Bearer fXHoedJMq-mdf8cqQvw5a4AY7SOb92McbJvDzNSP5q4'
```

Make sure you replace the token in the example with the token you obtained in Step #7.

The response should be an HTTP 200 with a JSON formatted FHIR Patient.