Regenning is the bread and butter of ChunkDr. This is done through the configured template world, hence why there's a configured main world and template world.

## Template World
This world specified simply acts as a backup world. When enough changes are done in the main world, ChunkDr goes into the template world, retrieves chunks in the template world, and pushes them to the damaged chunks in the main world.

So when a block is broken, for example, it gets stored in a queue to be restored. Similarly, for blocks exploding, the blocks exploded get restored. Entities also apply in this system too.

For example, if a mob is spawned in the main world, but isn't in the template world, it'll be removed on regen.

>[!NOTE]
> **Keep in mind**: Any changes made in the template world will be reflected to the specified main world on server startup. The queue also gets reset on server shutdown.

## Players Affected in a Regen
When players are in a chunk that's being regenerated, they'll be teleported right above the chunk to avoid potential suffocation. They would also be given slow falling for a configured amount of time.

The same goes for when they join the main world. When they leave the main world, we store their last location before they logged off. We then do the same thing when they are in a chunk that's being regenerated.