# URL's for over-the-air update servers

note: all of the URLs are appended with on of the following file names to get an update:
|File name   | Description |
|------------|-------------|
|`latest.ota`|Usually maps to the most recent version in that branch|
|`lkg.ota`   |The last known good version in the branch.  (only in the development branches?)|
|_version_`.ota`|The software for the given version.  The version number is often dotted numbers like #.##.#### |
|_version_`d.ota`|The software for the given developer version.  The version number is often dotted numbers like #.##.#### |


## Servers for production updates
Where Vector checks the following server(s) for over the air updates:

| Server | Description |
|--------|-------------|
|http://ota.global.anki-services.com/vic/prod/full/ |  This is for the production software updates |
|http://ota-cdn.anki.com/vic/unlock/werih2382df23ij/full/ | This is for the production software updates |
|https://ota-cdn.anki.com/vic/prod/full/ |  This is for the production software updates |

## Pre-release production software:

| Server | Description |
|--------|-------------|
|https://ota-cdn.anki.com/vic/beta/werih2382df23ij/full/ | Software that is "beta" release: software that is incomplete and may be very buggy |
|http://ota.global.anki-dev-services.com/vic/beta/lo8awreh23498sf/full/ |
|https://ota-cdn.anki.com/vic/userdev/werih2382df23ij/full/ |  Software that is "beta" release: software that is incomplete and may be very buggy |
|http://ota.global.anki-dev-services.com/vic/rc/lo8awreh23498sf/full/ | Software that is complete, being tested in preparation for a release |

## Software for developer robots
This software will not work on production robots.  It will work only on developer robots:

| Server | Description |
|--------|-------------|
|https://ota-cdn.anki.com/vic/dev/werih2382df23ij/full/ | Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master/lo8awreh23498sf/full/| Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master-dev/lo8awreh23498sf/full/| Software that is for developer robots |
|http://ota.global.anki-dev-services.com/vic/master-dev-latest/lo8awreh23498sf/full/| Software that is for developer robots |

### Unlock software for engineering units

| Server | Description |
|--------|-------------|
| http://ota-cdn.anki.com/vic/unlock/werih2382df23ij/full/ | Software updates for the recovery partitions for engineering units.  The is followed by _serial_number_`.ota`|

## Differential updates

The "full" in the URL can be changed to "diff" for differential updates from the previous version.