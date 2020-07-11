# Info
Dev Vectors are Vectors who have been unlocked by Anki with an OTA specially tailored to that robot. These robots have a flag set in software that lets them download special dev OTAs that regular production bots can't download. This firmware can include SSH, SCP, webViz (webserver that shows and lets you customize what is going on in his head), extra sounds, extra animations, and a lot more. 

# Ways in
## SSH
Dev firmware runs SSH as root at port 22. The key has been found in the OStarball for 1.6. 

The tarball can be downloaded here https://anki-vic-pubfiles.anki.com/license/prod/1.0.0/licences/OStarball.v160.tgz

The key itself can be downloaded here: https://mega.nz/file/kcw1GYwS#g7sd8uEJ5qtgZvInIYjNGyQp9ez_bgWzaUMUWit-MJM

## WebDAV
Dev firmware is WebDAV enabled and can be connected to via ports 8887-8889.

This can be used to put files into /persistent and /cache.