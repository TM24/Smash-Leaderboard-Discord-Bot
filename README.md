## Run the bot
If you have python installed great, otherwise install python 

once installed
go into the command line within that directory/file
## commands to run
 `py -3 -m pip install -U discord.py`
 
 ### if you get an error about audiop run
 `pip install audioop-lts`

to then run the bot you use 

 `py bot.py `

Whenever you want to run it 

## in OBS/stream
the text files that display the names and scores will have to be linked to the ones inside the bot folder

### commands currently implemented
`$set 'player 1' player2` create a new set being played, sets both players to score 0 

if there's a space in the name use "player 2" quotes

`$inc1` increment player1's score `$inc2` does the same but for player2

`$swap` swap the two player's names and scores
