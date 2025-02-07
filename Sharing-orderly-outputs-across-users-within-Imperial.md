You might occasionally  need the outputs of an orderly task that you have not/cannot run yourself. For instance, 
you could be a Mac user and cannot run the db_compilation task locally. Or say if you have run it on your Windows VM and
want to copy the outputs over to your local machine. This is very easy with orderly2. 

We will place all outputs that need to be shared across users on the "orderly-outputs" folder on the shared drive under
"PriorityPathogens".

1. Say Alice runs task 'db_extraction' on her machine and wants to share the outputs with Bob. She will first map the shared drive on her machine.

2. Then Alice adds the orderly folder on the shared drive as an orderly "location" as follows:

   ``` 
   orderly2::orderly_location_add(
     name = "pp-network-drive", args = list(path = "/Volumes/PriorityPathogens/orderly-outputs/"), 
     type ="path")
   ```
Here, "name" can be anything, and "args" should be the fully qualified name of the "orderly-outputs" folder as seen from Alice's machine.
   
3. Then Alice "pushes" the output of the "db_extraction" task to this location as follows

```
orderly_location_push(packet_id, "pp-network-drive")
```
where 'packet_id' is replaced by the id of the orderly run that Alice wants to push. Alice can find this id by looking at the archive/db_extraction folder.

4. To get this packet, Bob also adds the orderly-outputs folder as an orderly location to his orderly project following the instructions above. Then, Bob runs

```
orderly_location_pull_metadata(location = NULL, root = NULL, locate = TRUE)
```

This allows orderly2 to retrieve the necessary metadata from all locations.

5. Finally, Bob can pull the outputs from the shared drive
   
```
orderly2::orderly_location_pull_packet(<ids>)
```
where "ids" is the set of ids that Bob wants to pull to your local machine. Bob can look into the orderly-outputs folder to get the id, or ask Alice for it. Alternatively, he can simply run 

   
```
orderly2::orderly_location_pull_packet()
```

which will pull all the outputs to his local machine.

If you encounter any issues with the above steps please reach out to Sangeeta for help.