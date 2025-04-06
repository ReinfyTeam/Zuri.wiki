### Frequently Asked Questions & Known Issues

- **Do you support PMMP forks?** ☢  
    - No, Zuri is designed to work exclusively with PocketMine-MP.

- **How can I change the max violations?** ⚠  
    - You can adjust the max violations for any module using the `/zuri ui` command, or you can manually modify them in the config file.

- **I have a plugin that modifies block breaking, and I've been flagged by the anti-cheat. What should I do?** 🤷‍  
    - Check the plugin developer’s documentation for instructions on how to bypass the anti-cheat for any actions related to block breaking.

- **Does Zuri support version 5.0.0?** 🤔  
    - Yes, Zuri supports the 5.0.0-latest version!

- **How can I update the plugin if I'm using an older version?** 😓  
    - You can download the latest release from GitHub or Poggit. If you want to use a development build, you can download the PHAR file from Poggit CI, but be aware that some issues may still occur.

- **I'm getting false kicks. What should I do?** 😰  
    - If you're experiencing false kicks, please report the issue on GitHub. Be sure to include relevant attachments so we can confirm and reproduce the bug.

- **`TypeError: "ReinfyTeam\Zuri\checks\Check::enable(): Return value must be of type bool, null returned"` bug.**  
    - This issue is related to an outdated configuration. Please update your config file. This bug was prevalent in `v1.1.3x` and has been resolved in later builds. Always use the latest build for optimal performance, as this is a fast-developing plugin.

- **I'm getting errors. What should I do?**  
    - If you're encountering errors, please report them immediately on GitHub. As this is a fast-development plugin, many issues are fixed quickly across multiple commits. Keep in mind that some releases may have unforeseen bugs, so reporting them helps us resolve issues promptly.

- **Can I use Zuri for my practice server? Will it be accurate for this purpose?**  
    - Zuri may not guarantee perfect accuracy for your server. However, you can disable specific checks that are false-flagging players or adjust constants if you're concerned about false positives.

- **I use WaterdogPE proxy, and when I join with the network IP limit enabled, the proxy IP is used during login. How can I fix this so players can join?**  
    - This issue occurs when WaterdogPE doesn't pass the login extras to your server, which prevents it from capturing the player's public IP address. You can use one of these plugins to resolve the issue:  
      - [WaterdogPE-IP-XUID-Fixer by supercrafter333](https://github.com/supercrafter333/WaterdogPE-IP-XUID-Fixer)
      - [WaterdogPE-LoginExtras-Fix by xxAROX](https://github.com/xxAROX/WaterdogPE-LoginExtras-Fix)
      - Alternatively, you can use any plugin that modifies and fixes the LoginExtras in WaterdogPE.
