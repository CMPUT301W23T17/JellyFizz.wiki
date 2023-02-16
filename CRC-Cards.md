
# Player
| Responsibilities | Collaborators |
| --- | --- |
|Remove/ Add QR_Code|QR Code |
|Check if QR_Code is valid (if it does not exist in the list)| Player_Profile |
|Get highest and lowest scoring QR_Code| Owner | location of the player |
|Get sum of score of QR_Code / total number of QR_Code| Search interface | 
|Search nearby QR codes by using geolocation (regardless if they have never been scanned before)| Playing Interface | 
|Stores list QR_Code a player have scanned| | 
|Display sum of scores of the the QR codes| | 
|Display total number of QR codes that the user has scanned| | 
|Store the current location of the player| | 
|Check other player have scanned the same QR code| | 
|Set the privacy mode of the player| | 
|Search functionality of QR codes and other players| | 
|Scan QR codes and recode a photo of the location or object, and the geolocation of the location or object| | 

# Owner 

| Responsibilities | Collaborators |
| --- | --- |
|Convert big images to small images before storing |Player |
|Store images| |

# QR_Code
| Responsibilities | Collaborators |
| --- | --- |
| Hold geolocation | Player |
| Hold image of location | Owner |
|Store the list of player have scanned the QR code| Owner | Comment |
|Store unique human readable name|  | 
|Store visual representation of QR code | | 
|Store player’s comment on QR codes| | 
|Mode for recorded data (Public, private)| | 
|Hold scoring system | |


# Player_Profile

| Responsibilities | Collaborators |
| --- | --- |
| Store unique username and contact information, ID of each device | Player |
| Visit other player’s profiles | |
| Search other players by username | |

# Visual System

| Responsibilities | Collaborators |
| --- | --- |
| Setting the bit to draw the visual system for each of QR code | Public QR_Code (Parent)|

# Comment

| Responsibilities | Collaborators |
| --- | --- |
| Store unique username and contact information, ID of each device | Player |
| Store the comment of player in specific QR code| QR_code |
