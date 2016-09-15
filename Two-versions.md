# Swapping between stable IsoriX and its development version

It is possible to have two versions of __IsoriX__ (or in fact two versions of any package) installed in your system simultaneously and to swap from one version to another effortlessly using the package __devtools__.

## Installation

First, install the stable version of __IsoriX__ as you would normally do:
```R
install.packages("IsoriX")
```


Second, install the development version within the `dev_mode`:

```R
library(devtools)
dev_mode(on=TRUE)
install_bitbucket("courtiol/IsoriX_project/IsoriX")
dev_mode(on=FALSE)
```
Note that by default the path used by __devtools__ may be inappropriate but I did not find a way to change it without having to then specify it all the time to load the library. So for now, let's keep it simple.

## Usage

To use the stable version of __IsoriX__, just do:

```R
library(IsoriX)
```

**OR**, to use the development version of __IsoriX__, just do:

```R
devtools::dev_mode(on=TRUE)
library(IsoriX)
```

For the time being __IsoriX__ does not detach properly, so it means that you will have to restart R if you want to swap from one version to the other.
