Welcome to the Betternav_plugin wiki!

# Permissions set on the commands

commands:
  bn:
    description: show explanation of commands
    aliases: [bnhelp]
    permission: betternav.bn


  getlocation:
    description: show location of the player
    aliases: [toggle]
    permission: betternav.getlocation


  savelocation:
    description: save location on map
    aliases: [save]
    permission: betternav.savelocation


  showlocations:
    description: show locations saved
    aliases: [showpossiblelocations]
    permission: betternav.showlocations

  showcoordinates:
    description: show coordinates of saved location
    aliases: [getcoordinates]
    permission: betternav.showcoordinates

  nav:
    description: navigate to
    aliases: [goto]
    permission: betternav.nav

  del:
    description: delete
    permission: betternav.del

  navplayer:
    description: navigate to player
    permission: betternav.navplayer

  stopnav:
    description: stop navigation
    permission: betternav.stopnav


permissions:
  betternav.bn:
    description: Allows bn command
    default: true


  betternav.getlocation:
    description: Allows getlocation command
    default: true


  betternav.savelocation:
    description: Allows savelocation command
    default: true


  betternav.showlocations:
    description: Allows showlocations command
    default: true


  betternav.showcoordinates:
    description: Allows showcoordinates command
    default: true


  betternav.nav:
    description: Allows nav command
    default: true

  betternav.del:
    description: Allows del command
    default: true

  betternav.navplayer:
    description: Allows navplayer command
    default: true

  betternav.stopnav:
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