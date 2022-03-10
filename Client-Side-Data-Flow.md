# Data Management
As a SPA, data will be managed mostly client-side. This gives us the advantage of a faster web page, which is one of the goals of the application. However, this means that data will need to be thoroughly managed client-side, to prevent de-syncing and duplication.

* Endpoint calls located in `src/adapters`
* [Zustand](https://github.com/pmndrs/zustand) used for state management and wraps adapter functions, located in `src/stores`

## Table of contents


- [Data Flow](#data-flow)
  - [1. Initial Load](#1-initial-load)
  - [2. Component Use](#2-component-use)
  - [3. State Updates](#3-state-updates)
- [Tweets Management](#tweets-management)
  - [Goals](#goals)
  - [Issue](#issue)
  - [Solution](#solution)

## Data Flow

### 1. Initial Load
Three endpoints are called at the initial load (function is `rootStore::initTweetsAndTags`), which is the tags endpoint, liked tweets endpoint, and extra tweets endpoint (see [Tweets Management](#tweets-management)).

There are minor inconsistency in fetch status and error handling. 
* `tags`: Fetch state stored in global state `tagsStatus`
* `tweets`: Fetch state handled locally in `<TweetsGallery>`, as tweets are most likely to have errors from the Twitter API, and error message will be displayed in this component.
* `extraTweets`:  Fetch and error handled in same state as tweets

### 2. Component Use
The `<Header>` and `<TweetsGallery>` components from `src/scenes/MainScene` consumes `tags` and `tweets`. 

### 3. State Updates
Multiple components can update states, using functions from the zustand store. These functions are responsible for updating the client-side state as well as make API calls to update the database.



## Tweets Management

### Goals
In order to allow for the best speed and flexibility on the client side, most data should be fetched as soon as possible. To prevent syncing issues, Tweets should be largely fetched from the API as opposed to being stored on a database.

### Issue
Due to Tweet pagination, some Tweet data (AST) may not be available when needed, when a tag is selected. Furthermore, fetching further pages does not guarantee that the Tweet data will be found, as it may have been deleted.

### Solution
All missing Tweets not loaded from the first liked tweets page will be loaded on page start into an extra store. When tags are loading images, the extra store will be merged into the main tweet store before filtering.