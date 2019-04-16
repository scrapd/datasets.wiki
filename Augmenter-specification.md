## Goal

The goal of the augmenter is to automatically augment the raw data sets with extra information. An example is the geocoding augmenter which adds coordinate to a fatality entry.

## How it works

An augmenter reads a data set, uses the content to perform operations or to query services, and returns the augmented data.

## Conventions

* Input
  * A JSON file representing the data set.
  * The internal format is a list of objects.
* Output
  * on-screen or in-place

### Naming

* The general format is: `scrapd-augmenter-{operation_or_type}-{service}`.
  * `operation_or_type`: the type of operation performed by the augmenter or the type of data added to the data set
  * `service`: the name of the service used to perform the operation or retrieve the data
* All the components of the name must be in lower case

#### Examples
* scrapd-augmenter-geocoding-geocensus
* scrapd-augmenter-geocoding-tamu