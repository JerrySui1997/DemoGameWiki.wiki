## Variables    
**resourceID**	ID index    
**totalResources**	Length of resourceID    
**ResourceUIs**	Array containing all resource Updater    
**resourcesArray**	Native Array of all resources value by ID index    

## Methods    

**UpdateResource**(resourceID ID, int value) – public.    
* Creates a job for updating resource    
* Ensures Job is complete    
* Start a coroutine to broadcast the resource change.   
 
**BroadCastChange**(resourceID changedID) - private    
* Loop over the entire UIupdater array over multiple frame and update the relevant resource.    


You only need to access UpdateResource on collecting node and production node