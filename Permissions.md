Welcome to the Betternav_plugin wiki!

# Permissions set on the commands

  **betternav.bn:**  
    description: Allows bn command  
    default: true  


  **betternav.getlocation:**  
    description: Allows getlocation command  
    default: true  


  **betternav.savelocation:**   
    description: Allows savelocation command  
    default: true  


  **betternav.showlocations:**  
    description: Allows showlocations command  
    default: true  


  **betternav.showcoordinates:**  
    description: Allows showcoordinates command  
    default: true  


  **betternav.nav:**  
    description: Allows nav command  
    default: true  

  **betternav.del:**   
    description: Allows del command  
    default: true  

  **betternav.navplayer:**   
    description: Allows navplayer command  
    default: true  

  **betternav.stopnav:**  
    desciption: Allows stopnav command  
    default: true  


# Basic permissions for all commands 

  betternav.*:  
     description: permission for all commands  
     default: op  
     children:  
       betternav.bn: true  
       betternav.getlocation: true  
       betternav.savelocation: true  
       betternav.showlocations: true  
       betternav.showcoordinates: true  
       betternav.nav: true  
       betternav.del: true  
       betternav.navplayer: true  
       betternav.stopnav: true  