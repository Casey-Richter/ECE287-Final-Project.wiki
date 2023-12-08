The vga modules (VGA_cotroller.v and clks_converter.v) handle the conversion of game states into VGA output. 

The player,the movement of the player, and the shooting is in the player.v. 
Player.v also handles with the creation of the player, alien, and the movement of the alien and player. It also has implementation of collisions of the player's bullet and the alien.

When all the aliens are shot or hit then the win screen from text.v will appear. When the aliens reach a certain y-axis on the screen the lose screen from the text.v will appear.