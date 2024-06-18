# Release Features

Here is the list with the current WIP and previous releases and their intended or implemented features, respectively.

***

## [CURRENT] Release 0.1.0:

This is the first, minimal functionality release for Alma. The basic features for an ECS will be implemented within this release, with the objective of making version 0.1.0 workable for most use cases.

* [x] Add creation of `Entity` with any amount of `Component` within the model
* [x] Add removal of `Entity` from the model
* [ ] Add modification of any `Entity` composition
* [x] Add queries of all `Entity` by their archetype
* [x] Add queries of all `Entity` that contain a set of `Component` types 
* [ ] Add states to `Entity`
* [ ] Add modification of `Entity` states
* [ ] Add `Entity` queries by their state
* [ ] Add creation and addition of `Systems` to the model
* [ ] Schedule `Systems` to be executed in order of priority

## Release 0.2.0:

* [ ] Add serialization API 
* [ ] Add default serialization 

## Release 0.3.0

* [ ] Add general Alma configuration
* [ ] Add concurrency support and guarantee concurrency safety
