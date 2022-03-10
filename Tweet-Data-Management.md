# Tweet Data Management
As a SPA, data will be managed mostly client-side. This gives us the advantage of a faster web page, which is one of the goals of the application. However, this means that data will need to be thoroughly managed client-side, to prevent de-syncing and duplication.

## Goals
In order to allow for the best speed and flexibility on the client side, most data should be fetched as soon as possible. To prevent syncing issues, Tweets should be largely fetched from the API as opposed to being stored on a database.

## Issue
Due to Tweet pagination, some Tweet data (AST) may not be available when needed, when a tag is selected. Furthermore, fetching further pages does not guarantee that the Tweet data will be found, as it may have been deleted.

## Limitations
* Tweets are fetched from a single endpoint that retrieves liked Tweets and Tweet ASTs
* Tweets should not be stored in a database to it could require a long initial process depending on a user's likes count

## Solution
A special endpoint and data store is made specifically for tags that are missing data. Specifically, when a tag page is shown, the `TweetGallery` component will check if a there are tweet data that does not exist in root store's `tweets`. If so, it will call the `/api/tweet` endpoint with the Tweets required, which will be fetched into root store's `extraTweets`. This store is basically a temporary array for all ad hoc tweet data fetched, and will be re-used when other tags needs it.

### Main Changes
* `extraTweets` and `loadExtraTweets` in root store
* Extra tweet check in `TweetGallery`

## 