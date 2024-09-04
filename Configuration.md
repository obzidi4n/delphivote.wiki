# NuVotifier Configuration

NuVotifier is a essential dependency for DelphiVote, as it handles the incoming vote notifications from various voting sites. Here's how to set up NuVotifier to work seamlessly with DelphiVote:

## Installation

1. Download the latest version of NuVotifier from [their SpigotMC page](https://www.spigotmc.org/resources/nuvotifier.13449/).
2. Place the NuVotifier.jar file in your server's `plugins` folder.
3. Restart your server or use the reload command if supported.

## Configuration

After the first run, NuVotifier will generate a configuration file. You'll need to edit this to ensure it works correctly with your voting sites and DelphiVote.

1. Navigate to the `plugins/NuVotifier` folder.
2. Open the `config.yml` file in a text editor.

### Basic Settings

Ensure these basic settings are configured:

```yaml
enabled: true
port: 8192 # Make sure this port is open in your firewall
host: 0.0.0.0
```

### Tokens


### Vote Forwarding

To ensure DelphiVote receives vote notifications, set up vote forwarding:

```yaml
forwarding:
method: "pluginMessaging"
pluginMessaging:
channel: "nuvotifier:votes"
```

## Verifying the Setup

1. Restart your server after making these changes.
2. Check the console for any error messages from NuVotifier or DelphiVote during startup.
3. Try a test vote (many voting sites offer this option for server owners).
4. Check if DelphiVote registers the vote and provides the configured reward.

## Troubleshooting

- If votes aren't being registered, check the NuVotifier logs for any connection issues.
- Ensure the port you've set in the NuVotifier config is open on your server's firewall.
- Verify that the tokens in your NuVotifier config match those provided by your voting sites.
- Make sure both NuVotifier and DelphiVote are up to date.

## Additional Resources

- [NuVotifier Wiki](https://github.com/NuVotifier/NuVotifier/wiki)
- [DelphiVote Configuration Guide](#configuration) (link to your configuration section)

Remember to keep your NuVotifier and DelphiVote plugins updated for the best compatibility and security.


# DelphiVote Configuration

DelphiVote uses several configuration files:

1. `config.yml`: Main plugin settings
   - Database configuration
   - Language selection
   - Reward expiration time

2. `sites.yml`: Voting site configurations
   - List of voting sites with names and URLs

3. `reward_items.yml`: Define reward items and packages
   - Individual items or groups of items to be given as rewards

4. `reward_triggers.yml`: Set up reward triggers and thresholds
   - Conditions for when rewards should be given

5. `lang/messages-xx.yml`: Language files
   - Customizable messages in different languages