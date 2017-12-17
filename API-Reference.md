# Current API
## The API that reflects the current code is [hosted on swaggerhub](https://app.swaggerhub.com/apis/brightside/brightside/1.0.0).

# Future
There will be a mix of JSON-RPC and REST APIs, some served by foxx, some by Node.js.

## Calls From Third Party Applications
Third-parties will connect to this service, and request information about the uniqueness of individuals.
### Uniqueness Verification
The number of contacts a user has and each of their scores can be used by a third-party (along with the user's own score) to determine the likelihood of a user being unique.

#### getScore <public key identifying user>
Returns the user's score. This score, assigned by [anti-sybil systems](../anti-sybil-systems), represents a user's likelihood of being unique.
#### getAllScores <public key identifying user>
Returns set of the scores of a user's contacts. This will return the number and scores of a user's contacts, but not their public keys.
