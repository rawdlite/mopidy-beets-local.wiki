# Welcome to the mopidy-beets-local wiki!

This is work in progress done in the hope that it might be useful.

# Using beets and mopidy

### Play Songs from the commandline

You can add the result of a beets query to mopidy tracklist like so:
 
    beet ls -f 'file://$path' artist:Brian Eno album:Before And After Science | mpc add