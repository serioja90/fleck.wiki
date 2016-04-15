# Roadmap

The roadmap defines the features we would like to have in __Fleck__.


## Client

  - [ ] `:version` option for requests for action version specification.
  - [ ] Support for deprecations in responses, so that a consumer service could reply with a response and tell us if the action is deprecated.
  - [ ] Concurrency for responses fetching.

## Consumer
  - [ ] Support for action deprecation. A possible solution could be a new method of `Fleck::Consumer::Response`, which enables action deprecation notification.

