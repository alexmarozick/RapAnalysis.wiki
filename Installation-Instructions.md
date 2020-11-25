# System Requirements and Dependencies
Our service is built in Python 3.6.9 using Flask. It was tested in Linux environments. 
It uses virtual environments to separate dependencies and avert potential conflicts from the host's machine.
RapAnalyzer was deployed and tested in Heroku, a cloud service providing Unix servers. RapAnalyzer operates using data collected and stored on a MongDB Atlas cluster.  
The provided Makefile builds our app on linux machines. 

# Building the Virtual Environment and installing Dependencies

To Install, download or clone our repo with `git clone https://github.com/alexmarozick/RapAnalysis.git`

1. Navigate to the root of the repo
2. run `make` to build our project in a virtual environment. This does the following: 

    a. Builds a venv with requirements listed in `requirements.txt` and current version of LyricsGenius library

    b. Downloads the CMU Pronouncing Dictionary used for analyzing words by their phonemes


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
3. Under "Edit Settings", add a Redirect URI with the following form: `<yourURLHere>\spotify_login`. This should be the same as the redirect URL in your `config.ini`

[More information regarding Spotify for Developers here](https://developer.spotify.com/documentation/general/guides/app-settings/)


## MongoDB Client
*Not Required For Local Rhyme Detection Analysis, however, you cannot run the Rap Analyzer Website without supplying MongoDB credentials as specified in the config.ini*

If you wish to build our Rap Analyzer website locally instead of visiting it [here](https://rhyme-analyzer.herokuapp.com), you must construct a hosted Database using `buildDB.py` and MongoDB Atlas for our website to query. More on this in the Obtaining Lyrics section.  

1. Log in or create a MongDB Atlas account
2. Create a new project and a new cluster
3. Navigate to Database Access on the left sidebar
4. Create a user with Password Authentication and read/write access
5. Navigate back to clusters, Click "Connect", "Connect Your Application"
7. Select python 3.6 or later and copy the URL string for your cluster into the `CLIENT` field in `config.ini`
8. Fill in the `<username>` and `<password>` with the MongoDB User you just created and `<dbname>` with the name of your Cluster
9. In your Cluster create a database, enter the database's name in the `DB_NAME` field in `config.ini`


Once your Config.ini file is filled, type `make run` to run the server


Please proceed to the [Analyzing Lyrics](https://github.com/alexmarozick/RapAnalysis/wiki/Analyzing-Lyrics) Wikipage 