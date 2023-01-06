Here are some research and notes about tagging systems:

## about hierarchical filesystems 
And some ideas about a tagging filesystem

 * https://www.nayuki.io/page/designing-better-file-organization-around-tags-not-hierarchies

## TMSU
 * https://github.com/oniony/TMSU - a tagging virtual filesystem
   * see the home page: https://tmsu.org/
   * can I use the command-line tool, and ignore the virtual filesystem?
     * yes - do 'cd ~/Pictures ; tmsu files halloween'
   * would it be hard to write tmsu in python?
     * I don't think so, see:
       * https://github.com/oniony/TMSU/wiki/Database-Schema
       * https://python.hotexamples.com/examples/sh/-/tmsu/python-tmsu-function-examples.html

## Automatic tagging would be nice
 * can create tags using exif data (maybe with a shell exif querier, and tmsu command line)
 * can create tags using filesystem data?
   * detect year and month in file path?
 * can create tags using face detection or scene detection
 * can create tags using locality
   * what is the location, setting or trip of the pictures immediately before or after this one (and is the date proximal)?

## tabbles
 * see this commercial product: https://tabbles.net/



