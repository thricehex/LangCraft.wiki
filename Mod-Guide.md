### WorldGuard: 

 

Existing large regions based on earth IRL are intended mainly to maintain the language learning model. 

New WorldGuard regions are for two things: protecting a players home plot and protecting a creative mode city build 

Please do not set yourself as the owner of any regions unless you have been given the ruler title for that region. 

Please do not make claims of regions or countries for your faction. 

 

#### WorldGuard Documentation: 

https://worldguard.enginehub.org/en/latest/regions/commands/ 

 

#### WorldEdit Documentation: 

https://worldedit.enginehub.org/en/latest/commands/ 

 

#### Creating WorldGuard plot for user: 


Set the coordinates of the plot at one corner using //hpos1 while looking at the target block 

Set the coordinates of the opposing corner of the plot using //hpos2 while looking at the target block 

Run the following commands to expand the selected plot to include all ground below and air above: 

 

`//expand 255 up, //expand 255 down `

 

Create the region with the specified name – please structure plot names as "playername-#". For example, my first plot of land should be named thricehex-1 : 

 

`/region create regionname `

 

Please run the following commands with the assigned name of the region created and the player's username, respectively. This allows a user to manage and protect their property and overrides the policies of the region it is located within: 

 
``/region setpriority 50 regionname ``

``/region addowner regioname playername ``

``/region flag regionname passthrough -g nonmembers deny ``

``/region flag regionname pvp -g nonmembers deny ``

``/region flag regionname chest-access -g nonmembers deny ``



#### Example, guarding a plot for a player name kauffman: 

`/region create kauffman-1 `

`/region setpriority 50 kauffman-1 `

`/region addowner kauffman-1 kauffman `

``/region flag kauffman-1 passthrough -g nonmembers deny ``

``/region flag kauffman-1 pvp -g nonmembers deny ``

``/region flag kauffman-1 chest-access -g nonmembers deny ``

 

***

  

### Configuring Home Regions:  

Mod's will need to be available to configure a home region for a new player. 
 

`/lp user playername permission set group.regionname `

`/region addmember regionname playername `

 

#### Example, setting home region for player named kauffman to the murica region: 

`/lp user kauffman permission set group.murica `

`/region addmember usa kauffman `

 

#### Region Names: 

 arabia, brazil, centralasia, centroamerica, dprk, easteurope, maghreb, northasia, oceania, russia, scandinavia, southasia, southeastasia, southernafrica, sudamerica, westeurope, murica . 

 

***

 

### Unclaiming Faction Land: 

Mods must protect land for players and make sure that factions do not claim over a user's protected plot in their home region. 


`/f bypass `

`/f unclaim radius factionname `

`/f unclaim 2 testfaction `

 

#### If a faction achieves majority control over any region, the leader of that faction is entitled to the Ruler role: 

 

`/lp user playername permission unset group.default `

`/lp user playername permission set group.ruler `

 

#### If a player should no longer have this title then you can do the reverse: 

 

`/lp user playername permission unset group.ruler `

`/lp user playername permission set group.default `

 

#### Setting/removing build rights follows a similar process: 

 

`/lp user playername permission unset group.default `

`/lp user playername permission set group.crafter `

 

`/lp user playername permission unset group.crafter `

`/lp user playername permission set group.default `

 

***



### Setting Gamemode: 


`/gamemode type playername `


Example: 

`/gamemode survival kauffman `



***



### Setting time to day and clearing weather: 

`/time set 0 `

`/weather clear `



***


### CoreProtect: 


Turn on the inspector to right & left click blocks to get information about them and their placement history. 

`/co inspect `



***

 

### EssentialsX Documentation: 

Review these commands for tasks such as jail, ban, kick, etc. 

https://essinfo.xeya.me/commands.html 