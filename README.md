# A801TranslationFetcher-history
A history of the English and French translation files of Atelier 801's games. They're checked every hour, and each [commit](../../commits) is an update that added, changed or removed messages.

This is updated automatically by [A801TranslationFetcher](https://github.com/fewfre/A801TranslationFetcher), which also uses it to show when new messages were added. To search through the current files in any language, use [its page](https://projects.fewfre.com/a801/tools/translation_fetcher/) instead.

## Files
| Name starts with | Game |
|---|---|
| `tfm` | Transformice (also has messages from Fortoresse, Bouboum, and Nekodancer) |
| `dm` | Dead Maze |
| `tfmadv` | Transformice Adventures |

- `-en.txt` and `-fr.txt`: The game's translation file, decompressed but otherwise unchanged. Each message is `id=message`, with a `-` on its own line between them.
- `-new-ids.json`: The date each new id was added. Ids that were already there when this history started aren't included.
- `-all-ids.json`: Every id found so far, including ones that have since been removed. Used to tell which ids are new.

## License
The text in these files belongs to Atelier 801, so there's no license for reusing it here.
