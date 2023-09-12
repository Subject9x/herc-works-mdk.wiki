NOTES:
  Offsets are based on the extracted file's binary, NOT its location in the VOL file.

* 00x00 00 00  // unknown value  600 - all units hvae this
* 00x02 00 FF  //max reverse spee | reverse -1 * 0x02
* 00x04 00 00  // main speed bytes
* 00x06 00 00  // unknown value
* 00x08 00 00  // unknown value
* 00x0A 05 00  // Camera - which bone to be bind to!
* 00x0C 01 00  // unknown value - default on all hercs is 01 00
                    // 02 00 - herc won't move, only turret
                    // 03 00 - herc won't move, only turret
                    // 04 00 - herc won't move, only turret
* 0x0E 02 00  // Throttle - 01 seems to disable reverse.
                   // 00 00 - forward speed maxes out at 1/2 full speed but throttle guage shows full speed.
* 10x00 03 00  // Sets throttle keys to fwd/reverese, test: 06 made herc turn left/right on throttle keys.
                    //07 - plays herc fall-over animation fwd/backward
                    //08 - DBSIM crash
* 10x02 04 00  // Pitch somehow: test of 0500 creates an infinitly rotating 'up' pitch loop on the torso.
                    //test of 0200 - right arrow key accelerates all around to reverse and then forward...
                    //test of 0600 - herc auto turns left or right at 0kph
                    //test of 0800 - right key crashes DBSIM
* 10x02 90 01  // unknown value - Colossus has this but Samson / thawk dont
                    
* 20x0C 00  // something to do with animation check, using outlaw value in colossus results in colossus movings slow.