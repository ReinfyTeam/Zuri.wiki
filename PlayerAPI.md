## PlayerAPI

PlayerAPI is all about collecting data that goes beyond just what the player is doing in-game. It gathers information to improve checks and help make the overall experience smoother and more accurate.

## Getting started with PlayerAPI
To call this instance you have two options:

1. Calling from Directly through API.
    ```php
    $playerAPI = PlayerAPI::getAPIPlayer(<pocketmine\player\Player class>);
    ```
2. Calling from PluginAPI
    ```php
    $playerAPI = API::getPlayer(<string | pocketmine\player\Player class>);
    ```