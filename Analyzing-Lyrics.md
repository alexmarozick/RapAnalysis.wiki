# Obtaining and Analyzing Lyrics

Our framework comes with two python scripts `analyzeSong.py` and `buildDB.py` which can be executed from the command line to analyze lyrics for rhymes one song at a time or build a database of analyzed songs for data analysis. run `source env/bin/activate` to activate your python venv before running these scrips:

## Building a Database of Analyzed Songs
While we cannot provide developers with our custom lyrics database hosted on MongoDB, developers can build their own either locally as JSON or remotely using MongoDB atlas. (See Installation Instructions for instructions for creating a MongoDB database)

### Local Database
   1. Create a list of artists you would like to analyze rhymes for or use our provided `testrappers.txt` to test a small lists of artists. Custom list Must only include names of artists separated by newlines:

            A1
            A2
            ...
            An 

   2. run `python3 buildDB.py --local NUMSONGS ARTISTLIST.txt`
   3. buildDB will use LyricsGenius to download lyrics for `NUMSONGS` songs by the artists listed in your text file, analyzing every song that contains valid lyrics, and saving your newly generated database as a json file of the given format:


    {Database: 
        {'artist1' : [
                    {'song1': "songName" , 'lyrics' : "lyrics go here", 'rhyme' : [[List of Rhyme Numbers] per section], "marked": [[lyrics delimnated with rhyme numbers] per section ]}
                   {'song2': "songName" , 'lyrics' : "lyrics go here", 'rhyme' : [[List of Rhyme Numbers] per section], "marked": [[lyrics delimnated with rhyme numbers] per section ]}
                    ]
        }
        {'artist2' : [
                    {'song1': "songName" , 'lyrics' : "lyrics go here", 'rhyme' : [[List of Rhyme Numbers] per section], "marked": [[lyrics delimnated with rhyme numbers] per section ]}
                    {'song2': "songName" , 'lyrics' : "lyrics go here", 'rhyme' : [[List of Rhyme Numbers] per section], "marked": [[lyrics delimnated with rhyme numbers] per section ]}
                    ]
        }
    }


1. Batch Analysis generating a MongoDB Database
   1. If you opted to create a MongoDB database, running `python3 buildDB.py --remote NUMSONGS YOURTEXTFILE.txt` 
   2. This will download and analyze the same songs then upload all data to your MonoDB database listed in the `config.ini`


## Analyzing A Single Song 
executing `analyzeSong.py` from the command line performs rhyme detection on a supplied text file with lyrics copied from Genius.com and can be used in the following manner: 
    
    python3 analyzeSong.py [-t][-j] FILENAME
    -t : FILENAME == is a text file of lyrics copied from Genius.com
    OR
    -j : FILENAME is a json file generated from BuildDB.py
    used to re-analyze a previously built database if the rhyme detection algorithm is updated 

`analyzeSong.py` outputs a JSON file of the same format as `buildDB.py`

## Re-Analyzing a previously built database 
`analyzeSong.py` can be used with the `-j` flag to re-analyze a database built with `buildDB.py` this takes significantly less time than building the database as it does not involve searching for lyrics through LyricsGenius


## Interpreting Results 




Run `make activate` to activate the Rap Analysis python venv before running `analyzeSong.py` or `buildDB.py`

While we cannot provide developers with our custom lyrics database hosted on MongoDB, developers can obtain data to test and improve upon our Rhyme Analysis algorithm using a database of their own in three ways:
1. Copying song lyrics from Genius.com
   1. With this method, you can analyze a song one at a time by copying lyrics directly from Genius.com into a text file then running `python3 analyzeSong.py YOURTEXTFILE.txt`

The following two methods are intended for developers looking to do data analysis on a large batch of analyzed songs. 

