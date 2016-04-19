# Roadmap

The roadmap defines the features we would like to have in __Fleck__.


## Fleck

  - [ ] A test mode for `Fleck`, to be used for consumers test.
  - [ ] Define new tests for automated testing.
  - [ ] Default configuration for SSL/TLS connections.


## Client
  - [x] `:version` option for requests for action version specification.
  - [x] Support for deprecations in responses, so that a consumer service could reply with a response and tell us if the action is deprecated.
  - [x] Concurrency for responses fetching.
  - [x] Distinguish expired requests from normally executed requests, in order to be able to have a different behaviour for expired requests.
  - [x] Support `app_name` configuration, to be used as default `app_id` in requests.

## Consumer
  - [x] Support for action deprecation. A possible solution could be a new method of `Fleck::Consumer::Response`, which enables action deprecation notification.
  - [x] A `before` class method for `Fleck::Consumer`, which take a block as argument to be executed before consumer start. This could be useful if we want to initialize some instance variables before consumer start.
  - [x] Consumer `actions` support. This will be a map of actions to consumer methods, that will be used to automatically execute a method associated to a request action.
  - [x] Configuration option to disable consumer autostart.
