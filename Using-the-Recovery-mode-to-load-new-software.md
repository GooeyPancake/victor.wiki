The Recovery mode allows installing a new version of software on Vector -- or downgrading to an earlier version.

Step 1:  Go into recovery mode (follow the directions on Anki)
[https://support.anki.com/hc/en-us/articles/360009804394-#h_279886715391539948161727](https://support.anki.com/hc/en-us/articles/360009804394-#h_279886715391539948161727)

Step 2: Ensure the that the wifi is set up in the recovery mode; use the mobile app to set up the wifi but cancel before doing the update.

Step 4: Next tell Vector download the one you want.  
There two basic techniques to do this.

- The first technique is to DNS spoofing:  See   https://www.project-victor.org/ankifix/ and https://www.youtube.com/watch?v=-u_aHUu5_gA for a walkthru of these

- The other technique is to use the Bluetooth LE tool (in the tools folder). It lets you tell Vector the URL to download from from.  The drawback is that is Mac OS X only at the moment... (we do hope that other OS will be supported soon.)

Step 3: You need to put the new / old software someplace that Vector can get.  That depends on the technique you are going to use to tell Vector about the URl

- If you are going to use your own server, and do DNS spoofing, follow the links earlier

- If you are are using the bluetooth LE technique, you can use your own server, Anki servers, or other project Victor servers. See these

  + Project Victor (http://project-victor.org)
  + http://wire.my.to/ota
  + The firmware folder in this github repository
  + Other OTA URL’s can be found at: https://docs.google.com/document/d/1KZ93SW7geM0gA-LBXHdt55a9NR1jfKp7UZyqlRuokno/edit


