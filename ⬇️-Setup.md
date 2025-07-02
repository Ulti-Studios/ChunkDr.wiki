## Way #1
1. Add plugins ChunkDr and Multiverse-Core (if you don't already have them).
1. Reboot your server (**DO NOT USE /RELOAD OR PLUGMAN AS OTHER PLUGINS MAY MALFUNCTION AND DATA MAY BE LOST. ALWAYS REBOOT YOUR SERVER WHEN ADDING NEW PLUGINS!**)
1. Do one of the following to set up the **template** world:
   - **Use a NEW world**: Use /mv create <worldname> <env> (additional parameters if needed) to create the template world.
   - **Use an EXISTING world NOT on your server**: Upload the world folder on your server and use /mv import <worldname> <env> (additional parameters if needed).
   - **Use a world ALREADY on your server that's imported in Multiverse**: Skip down to step 4.
1. Do one of the following to set up the **main** world:
   - **Use the NEW world you made or EXISTING world you UPLOADED in step 3**:
     1. Stop the server.
     1. Duplicate the world folder of the world you used in Step 3 and give it a different name.
     1. Delete uid.dat file and make a new file with the same name and file extension.
     1. Change ChunkDr config to represent the correct worlds.
     1. Start server.
     1. Use /mv import <worldname> <env> (additional parameters if needed) (Ignore the EOFException warning).
     1. Reboot your server one last time to enable the plugin.
   - **Use a world ALREADY on your server that's imported in Multiverse (cannot be the server's default world set in server.properties)**:
     1. Change ChunkDr config to represent the correct worlds.
     1. Reboot your server to enable the plugin.
1. The main world specified in world-name should now be synchronized with the template world you set. Enjoy!

## Way #2 (For creating both main and template worlds)
If you need to create both the main and template worlds, this video guide goes into another way of making it happen. Essentially, you need to create both worlds via Multiverse and make sure both worlds have the same files without corrupting the worlds.

[![ChunkDr Setup](https://github.com/user-attachments/assets/22e849aa-d75a-462a-90fb-8eae36172153)](https://www.youtube.com/watch?v=bxz5miluGWE)