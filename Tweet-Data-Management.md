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
All missing Tweets not loaded from the first liked tweets page will be loaded on page start into an extra store. When tags are loading images, the extra store will be merged into the main tweet store before filtering.