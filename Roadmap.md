# Roadmap

The roadmap defines the features we would like to have in __Fleck__.


## Fleck

  - [ ] A test mode for `Fleck`, to be used for consumers test.
  - [ ] Define new tests for automated testing.
  - [ ] Default configuration for SSL/TLS connections.
  - [ ] Logger filters for sensitive data.
  - [ ] Multiple hosts support for both client and consumer.
  - [ ] Environment for client and consumer.

## Consumer
  - [x] Allow to start consumer in blocking and non-blocking mode, when autostart is disabled.
  - [x] Customized prefetch with the possibility to leave the default RabbitMQ value.
  - [x] Prevent from using reserved method names as actions.