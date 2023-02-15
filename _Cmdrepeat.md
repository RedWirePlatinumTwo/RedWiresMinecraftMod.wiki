# Required Parameters
- `[timestorepeat]` - The amount of times to repeat the command. Maximum 1,000.
- `[cmdmessage]` - The command.. but in message form.
# Description
- Executes `[cmdmessage]` `[timestorepeat]` times. For the sake of not potentially crashing your game, you cannot use cmdrepeat within a cmdrepeat.
- Requires cheats: yes
# Change History
- [3.8.0](Changelog#380): Introduced command.
- [3.8.3](Changelog#383): Reduced max command use times from 50,000 -> 1,000.
- [3.8.3](Changelog#383): The command will not execute if it uses the same command.