# Public worlds

`index.json` lists servers that players run themselves. The game's main menu shows them under **Public**,
asks each one who's playing, and joins by address. There are no official servers.

To list yours, open a pull request adding an entry:

```json
{
 "name": "Example Valley",
 "address": "play.example.com:26150",
 "description": "A friendly survival world.",
 "region": "EU West",
 "rules": "standard"
}
```

`name` (up to 40 characters) and `address` (`host` or `host:port`) are required. How to run a server is in
the game repository's `deploy/README.md`. Entries for servers that stay offline get removed.
