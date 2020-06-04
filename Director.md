What is the purpose of the Director in PGBR?  
It's main purpose is to serve as a permanent root node so that transitions between scenes can be seamless

Children of the Director are called branches, and should act like the current scene to their descendants  
It is these branches that are saved and loaded.

In our current game, scenes are islands. The director helps us load islands under a common root node, without needing to change scenes. However, if the game was more like GTFO, the entire map could be separated into discrete zones which act like islands. Once an 'island' is too far away from the player, it can be cleared. Likewise, when a new door is reached, the next room can be loaded in without changing scenes.

Besides that, the Director also delegates user input control towards a player node (which can be selected in _player_path)  
The Director also provides an easy way for all nodes to find the Navigation node within the same branch (get_navigation(node)).  
Lastly, the Director provides an easy way to raycast from a Camera