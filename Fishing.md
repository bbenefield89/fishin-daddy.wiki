# Remove the fish models
Instead of using 3D models for fish and having the logic run to have them move, nibble, etc., we're going to make it more like Stardew Valley or WoW. 

# Overview of fishing
What this means is that you can fish anywhere you'd like and once you cast you will eventually get a fish. You can't see the fish, but the bobber will start to move up and down as a fish is nibbling and will eventually go completely underwater when it's time to hook a fish. The three exclamations can be moved over the PCModel as a way to notify the player it's time to hook the fish.

# Fish is hooked
From there, the bobber should be completely submerged and eventually, there will be some kind of shader or particle effect of splashing on the water to signify the fish fighting the player. The fish will pull against the player creating tension on the line.

# Line Tension
If the player is reeling in a fish while it's fighting this will create line tension. Too much tension means the line will snap. There has been no decision on whether or not there will be a line tension meter displayed to the player or really any details other than the basics. For now, line tension will slowly decrease once the player stops fighting but reaching 100% tension will snap the line.

# Snapping the line
Right now there is no tackle box or an inventory system. There has been no decision on whether you need to actually provide any tools other than a fishing pole to go fishing. For now, snapping the line just means the fish is lost. The bobber will return to the player and the player can recast for another attempt at a new fish.

# Special fishing nodes
Just like in Stardew/WoW, there will be ripples in the water that indicate something special is happening in that location. This could be a school of fish, treasure, a mix of the two, etc.

# Schools of fish node
Schools of fish are a special fishing node in the water that indicate a lot of fish are in that location. This means it will take a significantly shorter time to get a fish to nibble on the hook. Perhaps this school of fish is a single type meaning all fish caught in this node will be the same, or they could be a mix of fish.

# Treasure node
Instead of catching fish, there will be a chance to catch items from fishing. Seeing as how there is no inventory system or any items in the game, what you will catch is still TBD.