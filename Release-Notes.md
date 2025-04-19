#Release Notes

We start with release 1.10, since prior to this release the notes were hosted on our MediaWiki at Rotterdam, which got hacked and is lost.

## Release 1.10
This release is the first in 3 years, since we ended the annual tournaments. It is focused on local experiments rather than on the ability to conduct tournaments over the Internet. It is also distributed in source form rather than being available through Maven Central. So to use it, it is necessary to download from Github, and build and install it locally with Maven.

Here are the major changes -

### [Issue 1160](https://github.com/powertac/powertac-server/issues/1160) - Updated infrastructure
* This release is built for Java 21, while the most recent release was built with Java 11 which has been out of support for a few years.
* We use a more recent version of the Spring framework.
* Uses the native Java Time infrastructure rather than the older Joda Time library.

### [Issue 1155](https://github.com/powertac/powertac-server/issues/1155) - Visualizer no longer supported
The web-based Visualizer is no longer part of this release. It was badly out of date and subject to a variety of security issues, and nobody was willing to invest the time in updating. In any casae, it's not really useful in a local experiment environment.

### [Issue 1161](https://github.com/powertac/powertac-server/issues/1161) - Weather data can now be extracted from existing state log
This is important for running multiple treatments in experiments with identical weather data.

### EvCustomer model is no longer supported
The EvCustomer model was an bottom-up model of individual EVs. The newer EvCharger model is a scalable population model that correctly models storage state, and can support V2G operation.

