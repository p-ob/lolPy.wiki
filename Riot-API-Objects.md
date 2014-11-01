All Riot API objects come in the form of standards json objects (dictionaries in Python). This makes it really easy to map the objects into custom Python classes. All custom Python classes relating to these json objects are located in the root of the `riot` folder.

***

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
1. `average_assists`
1. `average_champions_killed`
1. `average_combat_playerScore`
1. `average_node_capture`
1. `average_node_capture_assist`
1. `average_node_neutralize`
1. `average_node_neutralize_assist`
1. `average_num_deaths`
1. `average_objective_player_score`
1. `average_team_objective`
1. `average_total_player_score`
1. `bot_games_played`
1. `killing_spree`
1. `max_assists`
1. `max_champions_killed`
1. `max_combat_player_score`
1. `max_largest_critical_strike`
1. `max_largest_killing_spree`
1. `max_node_capture`
1. `max_node_capture_assist`
1. `max_node_neutralize`
1. `max_node_neutralize_assist`
1. `max_num_deaths`
1. `max_objective_player_score`
1. `max_team_objective`
1. `max_time_played`
1. `max_time_spent_living`
1. `max_total_player_score`
1. `most_champion_kills_per_session`
1. `most_spells_cast`
1. `normal_games_played`
1. `ranked_premade_games_played`
1. `ranked_solo_games_played`
1. `total_assits`
1. `total_champion_kills`
1. `total_damage_dealt`
1. `total_damage_taken`
1. `total_deaths_per_session`
1. `total_double_kills`
1. `total_first_blood`
1. `total_gold_earned`
1. `total_heal`
1. `total_magic_damage_dealt`
1. `total_minion_kills`
1. `total_neutral_minions_killed`
1. `total_node_capture`
1. `total_node_neutralize`
1. `total_penta_kills`
1. `total_physical_damage_dealt`
1. `total_quadra_kills`
1. `total_sessions_lost`
1. `total_sessions_played`
1. `total_sessions_won`
1. `total_triple_kills`
1. `total_turrets_killed`
1. `total_unreal_kills`
  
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
Maps the participant (i.e. summoner) object
### Fields
1. `champion_id`
1. `masteries`
1. `participant_id`
1. `runes`
1. `spell_id1`
1. `spell_id2`
1. `stats`
1. `team_id`
1. `timeline`
1. `player`

## ParticipantStats
WIP

## ParticipantTimeline
WIP

## Player
Maps the general summoner information
### Fields
1. `name`
1. `id`

## RankedStats
Maps all statistics recorded by RiotGames for an individual summoner
### Fields
1. `champions`

## Rune
WIP

## SummaryStats
Maps all general stats for all match types for an individual summoner
### Fields
1. `stat_type`
1. `wins`
1. `average_assists`
1. `average_champions_killed`
1. `average_combat_playerScore`
1. `average_node_capture`
1. `average_node_capture_assist`
1. `average_node_neutralize`
1. `average_node_neutralize_assist`
1. `average_num_deaths`
1. `average_objective_player_score`
1. `average_team_objective`
1. `average_total_player_score`
1. `bot_games_played`
1. `killing_spree`
1. `max_assists`
1. `max_champions_killed`
1. `max_combat_player_score`
1. `max_largest_critical_strike`
1. `max_largest_killing_spree`
1. `max_node_capture`
1. `max_node_capture_assist`
1. `max_node_neutralize`
1. `max_node_neutralize_assist`
1. `max_num_deaths`
1. `max_objective_player_score`
1. `max_team_objective`
1. `max_time_played`
1. `max_time_spent_living`
1. `max_total_player_score`
1. `most_champion_kills_per_session`
1. `most_spells_cast`
1. `normal_games_played`
1. `ranked_premade_games_played`
1. `ranked_solo_games_played`
1. `total_assits`
1. `total_champion_kills`
1. `total_damage_dealt`
1. `total_damage_taken`
1. `total_deaths_per_session`
1. `total_double_kills`
1. `total_first_blood`
1. `total_gold_earned`
1. `total_heal`
1. `total_magic_damage_dealt`
1. `total_minion_kills`
1. `total_neutral_minions_killed`
1. `total_node_capture`
1. `total_node_neutralize`
1. `total_penta_kills`
1. `total_physical_damage_dealt`
1. `total_quadra_kills`
1. `total_sessions_lost`
1. `total_sessions_played`
1. `total_sessions_won`
1. `total_triple_kills`
1. `total_turrets_killed`
1. `total_unreal_kills`

## Timeline
WIP
