# URL's for over-the-air update servers
Credit: almost all of this information is from @Wire

note: all of the URLs are appended with one of the following file names to get an update:
|File name   | Description |
|------------|-------------|
|`latest.ota`|Usually maps to the most recent version in that branch|
|`lkg.ota`   |The last known good version in the branch.  (available in every branch except for `prod`)|
|_version_`.ota`|The software for the given version.  The version number is often dotted numbers like #.##.#### |



## Servers for production updates
Where Vector uses the following server(s) for over the air updates:

| Server | Description |
|--------|-------------|
|http://ota.global.anki-services.com/vic/prod/full/ |  This is where production software updates are stored, and where Vector downloads from during setup. |
|https://ota-cdn.anki.com/vic/prod/full/ |  This is where production software updates are stored, and where Vector checks for/downloads an update during operation. |

# Developer unit firmware:

## Pre-release software:

| Server | Description |
|--------|-------------|
|https://ota-cdn.anki.com/vic/beta/werih2382df23ij/full/ | Software that is "beta" release: software that is incomplete and may be very buggy |
|http://ota.global.anki-dev-services.com/vic/beta/lo8awreh23498sf/full/ |
|https://ota-cdn.anki.com/vic/userdev/werih2382df23ij/full/ |  Software that is "userdev" release: these contain SSH but no other dev features, like webviz. |
|http://ota.global.anki-dev-services.com/vic/rc/lo8awreh23498sf/full/ | Software that is complete, being tested in preparation for a release. This is the default address for dev Vectors' recovery firmware. |

## Dev-friendly firmware
This software was used for debugging, PR demos, adding features, and more at Anki:

| Server | Description |
|--------|-------------|
|https://ota-cdn.anki.com/vic/dev/werih2382df23ij/full/ | Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master/lo8awreh23498sf/full/| Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master-dev-latest/lo8awreh23498sf/full/| Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master-userdev/lo8awreh23498sf/full/|  |
|http://ota.global.anki-dev-services.com/vic/rc-dev/lo8awreh23498sf/full/|  |
|http://ota.global.anki-dev-services.com/vic/rc-userdev/lo8awreh23498sf/full/|  |

### Unlock software for engineering units

| Server | Description |
|--------|-------------|
| http://ota-cdn.anki.com/vic/unlock/werih2382df23ij/full/ | Software updates for the recovery partitions for engineering units.  This can be followed by _serial_number_`.ota`|

## Differential updates

The "full" in the URL can be changed to "diff" for differential updates from the previous version.