Client is the home for all method calls to the API. In order to use Client, a person requires:
>    1. API Key from RiotGames  
>    2. Summoner name  
>    3. Region  

With these three inputs, any method provided by RiotGames can be called.

# Calling Client
Here I assume you have installed lolPy to \PythonXX\Lib\site-packages so that you can simply do `from lolPy import Client`. However, you can also install lolPy directly to your source code. I also assume that `key` is defined by you at this point, whether via File IO, hardcoding, or whatever manner you wish.

`client = Client.Client("Dyrus", "na", key) # instantiates Client`  
` # now you can call any method in Client `  
` matches = client.ranked_match_history() `

# Methods

### ranked_match_history
retrieves the last 10 ranked games stored by Riot; this is time sensitive and the number of games may dwindle as information is dropped from the servers
### recent_match_history
retrieves the last 10 games, regardless of type. Same time sensitivity as above.
### ranked_stats
retrieves all stats for ranked games in the form of champion statistics; also carries aggregate stats for all ranked games
### summary_stats
retrieves all stats for all games, regardless of type. 
### change_search_parameters
change the query, such as summoner name and region