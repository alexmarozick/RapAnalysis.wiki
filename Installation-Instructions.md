# System Requirements and Dependencies
Our service is built in Python 3.6.9 using Flask. It was tested in Linux environments. 
It uses virtual environments to separate dependencies and avert potential conflicts from the host's machine.
RapAnalyzer was deployed and tested in Heroku, a cloud service providing Unix servers. RapAnalyzer operates using data collected and stored on a MongDB Atlas cluster.  
The provided Makefile builds our app on linux machines. 

# Building the Virtual Environment and installing Dependencies

To Install, download or clone our repo with `git clone https://github.com/alexmarozick/RapAnalysis.git`

1. Navigate to the root of the repo
2. run `make` to build our project in a virtual environment. This does the followng: 

    a. Builds a venv with requirements listed in `requirements.txt` and current version of LyricsGenius library

    b. downloads the CMU Pronouncing Dictionary used for analyzing words by their phonemes


# Configuring APIs
A template Config file is located in the `rap_analysis` folder. Rename this to `config.ini` and fill out the respective fields using the instructions below
## Genius API
A Genius Access Token is required to use our automated database builder (buildDB.py)

[Obtain an Access Token here](https://genius.com/api-clients)
1. Log in or Create An account
2. Click "New API Client"
3. Provide a name, App Website URL, and App Website URL. These do not matter, we used `127.0.0.1:5000/` for both URL and URI
1. Copy the Access Token to the `GENIUS_CLIENT_ACCESS_TOKEN` field in `config.ini`

## Spotify API 
A Spotify Client ID and Secret ID are required to deploy the RapAnalyzer Website and use our automated Database Builder

[Obtain the IDs Here](https://developer.spotify.com/dashboard/applications)
1. Log in with Spotify and Create a new App
2. Copy the Client ID and Client Secret to the `SPOTIPY_CLIENT_ID` and `SPOTIPY_CLIENT_SECRET` fields in the `config.ini`

## MongoDB Client
*Not Required For Local Rhyme Detection Analysis*
<!-- TODO: PUT THE LINK TO HOSTED HIROKU HERE -->
If you wish to build our Rap Analyzer website locally instead of visiting it [here](https://rhyme-analyzer.herokuapp.com), you must construct a hosted Database using `buildDB.py` and MongoDB Atlas. More on this in the Obtaining Lyrics section.  

1. Log in or create a MongDB Atlas account
2. Create a new project and a new cluster
3. Navigate to Database Access on the left sidebar
4. Create a user with Password Authentication and read/write access
5. Navigate back to clusters, Click "Connect", "Connect Your Application"
7. Select python 3.6 or later and copy the URL string for your cluster into the `CLIENT` field in `config.ini`
8. Fill in the `<username>` and `<password>` with the MongoDB User you just created and `<dbname>` with the name of your Cluster
9. In your Cluster create a database, enter the database's name in the `DB_NAME` field in `config.ini`


# Obtaining and Analyzing Lyrics
Run `make activate` to activate the Rap Analysis python venv before running `analyzeSong.py` or `buildDB.py`

While we cannot provide developers with our custom lyrics database hosted on MongoDB, developers can obtain data to test and improve upon our Rhyme Analysis algorithm using a database of their own in three ways:
1. Copying song lyrics from Genius.com
   1. With this method, you can analyze a song one at a time by copying lyrics directly from Genius.com into a text file then running `python3 analyzeSong.py YOURTEXTFILE.txt`

The following two methods are intended for developers looking to do data analysis on a large batch of analyzed songs. 

2. Batch analysis generating a local JSON Database
   1. Create a list of artists you would like to analyze rhymes for or use our provided `testrappers.txt` to test a small lists of artists. Custom list Must only include names of artists separated by newlines:

            A1
            A2
            ...
            An 

   2. run `python3 buildDB.py --local YOURTEXTFILE.txt`
   3. buildDB will use LyricsGenius to download lyrics for all songs of the artists listed in your text file, analyzing every song that contains valid lyrics, and saving your newly generated database as a json file

3. Batch Analysis generating a MongoDB Database
   1. If you opted to create a MongoDB database, running `python3 buildDB.py --remote YOURTEXTFILE.txt` 
   2. This will download and analyze the same songs then upload all data to your MonoDB database listed in the `config.ini`

