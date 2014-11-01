All Riot API objects come in the form of standards json objects (dictionaries in Python). This makes it really easy to map the objects into custom Python classes. All custom Python classes relating to these json objects are located in the root of the `riot` folder.

# Python Classes
Every class has some sort of point in mapping the json objects into more explicit classes. They are as follows:
## ChampionData
Maps simple champion data
### Fields
1. `id`
1. `name`
     
## ChampionStats
Maps the ranked statistics for an individual champion, or the general statistics on all champions, for a particular summoner
### Fields
1. `id`
1. `name`
1. `stats` *WIP
  
## Mastery
WIP
## Match
Maps all of the relevant information for a given match
### Fields
1. `id`
1. `map_id`
1. `match_creation`
1. `match_duration`
1. `match_mode`
1. `match_type`
1. `queue_type`
1. `season`
1. `teams`
1. `timeline`
1. `participant_ids`
1. `participants`
1. `match_details`

## Participant
## ParticipantStats
## ParticipantTimeline
## Player
## RankedStats
## Rune
## SummaryStats
## Timeline