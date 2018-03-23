# Overview
The bot works by signing in and listening for messages from the discord server. When it first connects, it looks at the last 100 messages from the utica-raids and utica-legendary-raids channels and treats them as if they were messages that were recieved while this bot was offline.

Note: There are old credentials for the bot in this repo. The old commits may have credentials, I'm not sure. None of them are valid anymore for obvious reasons.

# Filtering
Every message that comes in goes through a series of filters before it is send to the target channel. Here is the general flow of those steps:

1. The bot checks that it came from the right server and the correct channels ("utica-raids") (see [main.py:on_message](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L178))
2. The bot does another quick check to make sure that it is a message from GymHuntrBot about a raid (see [main.py:handle_message](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L143))
3. The bot then parses all of the information from the message about the raid or egg (see [main.py:on_message](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L145) and [main.py:parse_message](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L39))
4. The bot then checks to make sure that the information hasn't expired (raid ended or egg hatched) and if the raid is going to occur in an ExRaid eligible location. (see [main.py:handle_message](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L146))
5. If the information is deemed relevant and not already sent, the bot send the information to the target channel (see [main.py:forward_info](https://github.com/romejoe/UticaExRaidWatcher/blob/82ee647694c1ea71573b9ce58b61cee9eea23300/main.py#L103))