# Basic Placeholders

SuperBoard supports several placeholders that you can use in the configuration file (`config.yml`) to customize the appearance and content of your leaderboards. These placeholders dynamically display information related to the leaderboard and player data. Here are the basic placeholders available:

- `{title}`: This placeholder will be replaced with the current leaderboard title. You can use it to display the title of the leaderboard at various places within the plugin's configuration.

- `{date}`: Use this placeholder to insert the date of the leaderboard's last refresh. It dynamically updates to reflect the most recent refresh date.

- `{rank}`: This placeholder represents the player's leaderboard position. It will be replaced with the player's current rank on the leaderboard.

- `{name}`: Insert this placeholder to display the player's name. It will be replaced with the name of the player whose data is being shown on the leaderboard.

- `{value}`: Use this placeholder to display the player's value. It will be replaced with the value associated with the player's data on the leaderboard.

## Usage Example

To demonstrate how to use these placeholders, consider the following example configuration snippet:

```yaml
lines:
  - "{title} &7- &e{date}"
  - "&e&l{rank}. &r{name}: &a{value}"
```

In this example, the `{title}` placeholder is used within the lines field to display the current leaderboard title, including the date of the last refresh. The {rank}, {name}, and {value} placeholders are used within the lines section to format each player's entry on the leaderboard. The final output will include the player's rank, name, and value in the specified format.

Feel free to experiment with these placeholders and adjust the configuration according to your desired layout and formatting requirements.

In this example, the {title} placeholder is used within the leaderboard_title field to display the current leaderboard title, including the date of the last refresh. The {rank}, {name}, and {value} placeholders are used within the layout section to format each player's entry on the leaderboard. The final output will include the player's rank, name, and value in the specified format.

Feel free to experiment with these placeholders and adjust the configuration according to your desired layout and formatting requirements.

**All text input fields support PlaceHolderAPI**