# Core Design Points

* Simplicity
* Speed
* Visual

## Speed
One of the main purpose of this app is to be a way to scroll through massive amount of Twitter images quickly. To achieve this, speed is prioritized over consistency. This is reflected in the client-side state management, where all of the required user data are fetched on load. This allows user to switch between tags with almost no downtime, save for the tweet data being loaded. All update requests are asynchronous as to not block the render thread.

In order to address the main bottleneck: the Twitter API, a Redis instance is used to cache all requests as well as tweet data.