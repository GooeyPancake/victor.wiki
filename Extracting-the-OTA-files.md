
How to decrypt the OTA firmware files:

`openssl enc -d -aes-256-ctr -pass file:ota.pas -in apq8009-robot-boot.img.gz -out apq8009-robot-boot.img.dec.gz`
`openssl enc -d -aes-256-ctr -pass file:ota.pas -in apq8009-robot-sysfs.img.gz -out apq8009-robot-sysfs.img.dec.gz`


To use OpenSSL 1.1.0 or later, add “ -md md5” to the command:

`openssl enc -d -aes-256-ctr -pass file:ota.pas -md md5 -in apq8009-robot-boot.img.gz -out apq8009-robot-boot.img.dec.gz`

`openssl enc -d -aes-256-ctr -pass file:ota.pas -md md5 -in apq8009-robot-sysfs.img.gz -out apq8009-robot-sysfs.img.dec.gz`

(from https://groups.google.com/forum/#!searchin/anki-vector-rooting/openssl%7Csort:date/anki-vector-rooting/YlYQsX08OD4/fvkAOZ91CgAJ) 
