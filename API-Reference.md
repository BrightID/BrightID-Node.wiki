# Current API
## The API that reflects the current code is [hosted on swaggerhub here](https://app.swaggerhub.com/apis/brightside/brightside/1.0.0).

# API brainstorm for future versions
There will be a mix of JSON-RPC and REST APIs, some served by foxx, some by Node.js.

## Calls from the Brightside mobile client
Each request must be signed and timestamped. The timestamp ensures that if the request is intercepted, it can't be reused, and it establishes the order of create and remove operations affecting the same connection.

### Connection Operations

#### createConnection
Includes the public keys of the two users involved, an unsigned UTC timestamp, and a timestamp signed by both users.

This comes from an interaction that's recorded on the client. 

#### deleteConnection
Either party may choose to delete an interaction by providing an unsigned timestamp and the same timestamp signed with their public key.

This will remove the connection from social graph.

### Contacts
#### getAllContacts
Query the social graph and get all contacts by providing a public key.

## Calls From Third Party Applications
Third-parties will connect to this service, and request information about the uniqueness of individuals.
### Uniqueness Verification
#### getScore
Return information about the uniqueness of individual by providing a public key.

This score, assigned by anti-sybil systems, represents a user's likelihood of being unique.
#### getAllScores
Similar to getAllContacts, but instead of returning public keys, returns just a set of the scores of a user's contacts.

The number of contacts a user has and each of their scores can be used by a third-party (along with the user's own score) to determine the likelihood of a user being unique.
### Data Storage
#### addBiometricData
Associate biometric data with an public key. Will only be made available to the third-party providing the information to increase the certainty of uniqueness.