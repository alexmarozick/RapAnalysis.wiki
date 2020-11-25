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
    -j : FILENAME is a json file generated from BuildDB.py or analyzeSong.py
    used to re-analyze a previously built database if the rhyme detection algorithm is updated 

`analyzeSong.py` outputs a JSON file of the same format as `buildDB.py`

## Re-Analyzing a previously built database or song JSON
`analyzeSong.py` can be used with the `-j` flag to re-analyze a JSON file created by `buildDB.py` or a previous call to `analyzeSong.py` this takes significantly less time than building the database as it does not involve searching for lyrics through LyricsGenius. You may want to do this when testing changes to the Rhyme detection algorithm  Ex:

`python3 analyzeSong.py -j LyricsDatabase.json` 


## Interpreting Results 
A section's rhyme information is stored as a list of rhyme numbers: word A and word B rhyme if `RhymeList[IndexOf(A)] == RhymeList[IndexOf(B)]`, We use rhyme numbers to determine which color to ascribe to a set of words on the Rap Analyzer Web service. Rhyme numbers can also be used for statistical analysis, ex: taking the average number of unique rhymes per artist or comparing the number of rhymes album by album across an artist's discography. 

The `marked` field of the generated JSON files gives a visual representation of the rhyme numbers where the words of a song are encapsulated between their rhyme number: 

            0Dodgin'0 bullets, 0reapin'0 what you 1sow1
            And 0stackin'0 up the footage, 0livin'0 on the 1go1

            [0, -1, 0, -1, -1, 1, -1, 0, -1, -1, 0, -1, -1, 1]




