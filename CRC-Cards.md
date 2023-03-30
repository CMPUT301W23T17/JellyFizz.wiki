
# MainActivity
| Responsibilities | Collaborators |
| --- | --- |
|Check if user has created an account before on this specific device|HomepageFragment|
|Create navigation bar, changing fragment|MapFragment()|
||SearchFragment()|
||PlayerProfileFragment()|
||RankingFragment()|


# loginActivity 
| Responsibilities | Collaborators |
| --- | --- |
|Set and get owner name|MainActivity |
|Get owner’s email and owner’s phone number)||
|Handle expectation from owner input| |



# QrCode
| Responsibilities | Collaborators |
| --- | --- |
| Hold geolocation | Player |
| Hold image of location | Owner |
|Store the list of player have scanned the QR code| Owner | Comment |
|Store unique human readable name| | 
|Store visual representation of QR code || 
|Store player’s comment on QR codes| | 
|Mode for recorded data (Public, private)| | 
|Store binary string and hash string of the QrCode| SHA Generator| 
|Hold scoring system | |

# Bottom Sheet Dialog
| Responsibilities | Collaborators |
| --- | --- |
| Display nearby QrCodes as a list in a bottom fragment if clicked on Map | Map Fragment |
| Store the name, point and location of the QrCode | Nearby QrCode |



# Comment Dialog Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Display name of the player and their comment on that QrCode scanned | Comment Section |
| Display the recycler view when clicked on the button in QrCode Profile| CodeDetailsFragment|

# Comment Section

| Responsibilities | Collaborators |
| --- | --- |
| Store name of player and their comment on the given QrCode | Comment Dialog Fragment |
| Fetch the data from the firebase firestore | Firebase Firestore |

# Code Details Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Fetch information of the QrCode given hashString | Firebase Firestore |
| Store the name, visual representation, location and point of the QrCode| QrCode |
| Display the image of the related object to QrCode | |
| Allow user to come back to QrCode list using the back button | |
| Allows user to see the comment of all other players scanned the code | Comment Section, Comment Dialog Fragment |

# Homepage Fragment
| Responsibilities | Collaborators |
| --- | --- |
|Display owner ranking, score, name| Main Activity|
|Display greeting to current player| Login Activity|
|Create a button to show Instruction Dialog|Instruction Dialog |
|Create a button to open scanner|Capture Act |


# Instruction Dialog
| Responsibilities | Collaborators |
| --- | --- |
| Display the instruction for the game| Main Activity |

# Map Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Enable the usage of GPS to get current location of the user ||
| Enable the permission to share location of the phone when opening the app||
| Get the current location of the user and display on map ||
| Allows user to search location using place autocomplete||
| Fetch data from the database, finding Qr code that is within 500m of current location | Firebase Firestore|
| Display brief information of QrCode in form of list when clicked on Maps|Comment Dialog Fragment, Marker Tag|

# Marker Tag
| Responsibilities | Collaborators |
| --- | --- |
| Store the of all nearby QrCodes that share the same locations | Map Fragment |
| Store information of nearby QrCode within each marker| Nearby Code |

# Nearby Code
| Responsibilities | Collaborators |
| --- | --- |
| Store username, distance, point, location of QrCode | Map Fragment |
| Displayed in bottom fragment as recycler view| Bottom Sheet Dialog |

# New Code Activity
| Responsibilities | Collaborators |
| --- | --- |
| Read the string from the scanner, used to get other data for new QrCode | QrCode |
| Connect to next fragment where user can input more info on the newly scanned code||

# New Code Activity 2
| Responsibilities | Collaborators |
| --- | --- |
| Allow user to add comment and photo of relating object |Capture Act|
| Allow user to save new code to their data|Owner|
| Allow user to decide whether to save geolocation||

# Other Code List
| Responsibilities | Collaborators |
| --- | --- |
| Show the list of all QrCode scanned by that player |  |
| Allow player to see the highest and lowest QrCode score they scanned| QrCode Tag |
| Allow player to see QrCode profile they have scanned| CodeDetailsFragment |

# Other Player Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Show the name, total code scanned and score of other player ||
| Store the email and phone number of other player| Player Profile | 
| Allow current player to see other codes that other players have scanned| QrCode List | 

# Owner
| Responsibilities | Collaborators |
| --- | --- |
| Store username, player profile, total code scanned, score of the current player |loginActivity |
| Allow user to check if newly scanned code have ever scanned before| |
| Allow user to check if they scanned duplicated code| |
| Allow user to add new QrCode| |
| Allow user to remove existing QrCode| |


# Player Profile Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Display owner username, contact information score, ranking, total number of score scan | MainActivity |
| Display 2 of code visual representation|qrCodeList |
| Create “more”button to see the list of scanned QRcode  | logInActivity |

# QrCode Adapter
| Responsibilities | Collaborators |
| --- | --- |
| Uses to format the display of the list of QrCode scanned by player | QrCode List |
| Show the list of all QrCode scanned by that player in descending order of total points| |


# QrCode List
| Responsibilities | Collaborators |
| --- | --- |
| Show the list of all QrCode scanned by that player | QrCode Adapter |
| Allow player to see the highest and lowest QrCode score they scanned| QrCode Tag |
| Allow player remove a QrCode they have scanned| Owner |
| Allow player to see QrCode profile they have scanned| CodeDetailsFragment |


# QrCode Tag
| Responsibilities | Collaborators |
| --- | --- |
| Store the hash strong, score and score of next QrCode in the list | QrCode List|


# Rank
| Responsibilities | Collaborators |
| --- | --- |
| Get the list of player from database and sort the list |  Ranking Fragment |

# Rank Adapter
| Responsibilities | Collaborators |
| --- | --- |
| Display each player in the list| Ranking Fragment |
| Show owner ranking in both ranking type | Ranking Fragment |

# Ranking Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Display the ranking of total score or highest code of all player ( with their name and points)| MainActivity |
| Create two button to handle two type of ranking | LogInActivity |
| Show owner ranking in both ranking type | OtherPlayerFragment |
| See other player profile by clicking an item | |

# Search
| Responsibilities | Collaborators |
| --- | --- |
| Search player by username | Firebase Firestore |

# Search Fragment
| Responsibilities | Collaborators |
| --- | --- |
| Display matching player in terms of list| Search Fragment|
| Allow user to see other player profile on click| Other player profile fragment|

# Sha Generator
| Responsibilities | Collaborators |
| --- | --- |
| Convert a string into binary representation| NewCodeActivity |
| Convert a string into hexadecimal representation| PlayerProfileFragment |
| Convert a string into hexadecimal representation| qrCodeList|
| Convert a string into hexadecimal representation| CodeDetailsFragment |



