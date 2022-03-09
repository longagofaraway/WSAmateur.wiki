# Adding a new set

Adding a new set completely without programming is impossible for now, especially in these early stages, because not every effect is implemented in the game engine. Additionally, some card abilities may be too tricky to represent in WSAmateur's ability syntax notation, and it's easier to just hardcode them. But usually it's 1~3 tricky abilities per set.

To add a new set:

1. Using [wsmtools](https://github.com/ronelm2000/wsmtools) create wsmtools database by parsing some sources of cards. This database needs to contain only the cards you want to add to the game.

    ```ps
    wsmtools parse your_url
    ```

2. Run the 'migrate_from_wsmtools.py' script from WSAmateur's scripts directory.
    ```ps
    migrate_from_wsmtools.py wsmtools_db existing_db
    ```
    where wsmtools_db - path to the created in the step 1 wsmtools database.

    existing_db - path to the game's database. You can find it your AppData path: %appdata%/WSAmateur/cards.db on Windows, .local/share/WSAmateur/cards.db on Linux.

    Warning: launching the game can overwrite your database file silently if there's a new version available.

3. Some fields are needed to be set manually in the 'cards' table (this needs to be automated):

    - if a card is a counter or a backup, set column 'counter' to 1.
    - if a card mentions some cards in its text by full name, add these names in Japanese to the card_references column. For multiple names use '||' delimiter between names.

4. We need to update the file with the image links using script 'fetch_image_links.py' from scripts folder.

    ```ps
    fetch_image_links.py wsmtools_db output_file chosen_set
    ```
    wsmtools_db - the same wsmtools database
    output_file - cardImageLinks.json file from your AppData directory.
    chosen_set - filter wsmtools db by set, i.e. 'KGL'


Now all that is left is to fill card abilities.

TODO - add a doc about ablities in WSAmateur