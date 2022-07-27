# The bot functions in blocks that are connected together and make it whole.<br>

## Main / Index <br>
Calls and checks if every block is working, then activates their functionality <br><br>
![Main drawio](https://user-images.githubusercontent.com/107474038/180755640-478821eb-e30d-42ec-b4fe-41f629844629.png)
## Functionality<br>
When user sends a message with prefix check if command exist if it does do the command functionality. Depends on the command but you get the point <br> <br>
![functionality drawio](https://user-images.githubusercontent.com/107474038/180755649-07e6324c-fef8-4dfa-a5b7-08609851e22f.png)
## Command handler
On start it is called and checks the command folder for commands, every command it finds will be writen in objective array. <br>Then when command is called it checks if command exist then calls for it with callback()<br><br>
![command drawio](https://user-images.githubusercontent.com/107474038/180757325-97c768cd-4e14-4043-9ce6-a324d11aa47e.png)
## Music-Logic
On start creates a new music player then when some function is called it uses that player, and every time command is called it checks for events like when bot plays music it checks what is currently playing<br><br>
![musiclogic drawio](https://user-images.githubusercontent.com/107474038/180758433-a431a4dc-bb36-460e-a769-ad58bee941a6.png)
## DataBase
*to be added*

