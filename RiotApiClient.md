`RiotApiClient` is the home for all method calls to the API. In order to use `Client`, a person requires:
>    1. API Key from RiotGames    
>    2. Region  

With these two inputs, any method provided by RiotGames can be called.

# Calling RiotApiClient
Here I assume you have installed lolPy to \PythonXX\Lib\site-packages so that you can simply do `from lolPy import RiotApiClient`. However, you can also install lolPy directly to your source code. I also assume that `key` is defined by you at this point, whether via File IO, hardcoding, or whatever manner you wish.

`client = RiotApiClient.RiotApiClient(key, "na") # instantiates RiotApiClient `  
` # now you can call any method in Client `  
` player = client.search("drunk7irishman") `  
` matches = client.ranked_match_history() `

# Methods

### search
searches for a summoner in `region`, or searches for up to 40 summoners. Note that other methods only work one summoner at a time, so `RiotApiClient.summoner` and `RiotApiClient.summoner_id` will have to be updated for each summoner
### change_region
change the region; note that summoner ids are region specific  
### next
cycles to the next summoner (retrieve using `RiotApiClient.current_summoner`)
### ranked_match_history
retrieves the last 10 ranked games stored by Riot; this is time sensitive and the number of games may dwindle as information is dropped from the servers
### recent_match_history
retrieves the last 10 games, regardless of type. Same time sensitivity as above.
### ranked_stats
retrieves all stats for ranked games in the form of champion statistics; also carries aggregate stats for all ranked games
### summary_stats
retrieves all stats for all games, regardless of type. 
### match_details
returns specific information about a given match (requires the match id)
### champion_data
returns champion data, like names, ids, recommended items, etc. Can input an id to retrieve just one relevant entry
### rune_data
returns rune data; Can input an id to retrieve just one relevant entry
### mastery_data
returns mastery data; Can input an id to retrieve just one relevant entry
### item_data
returns item data; Can input an id to retrieve just one relevant entry
### summoner_spell_data
returns summoner spell data; Can input an id to retrieve just one relevant entry
### league_data
returns all leagues that summoner_id is a member of (3v3, 5v5, solo)