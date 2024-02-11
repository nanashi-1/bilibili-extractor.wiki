# List

This will list all the Anime found in the directory.

**Usage**

```
bilibili_extractor_cli list <INPUT>
```

**Arguments**

| Arguments | Decription |
| :-------: | ---------- |
| `<INPUT>` | The download directory taken from Bilibili. |

**Sample Output**

```
1.) Title: The Angel Next Door Spoils Me Rotten
    Episodes:
        The Angel Next Door Spoils Me Rotten EP01
        The Angel Next Door Spoils Me Rotten EP02
        The Angel Next Door Spoils Me Rotten EP03
        The Angel Next Door Spoils Me Rotten EP04
        The Angel Next Door Spoils Me Rotten EP05
        The Angel Next Door Spoils Me Rotten EP06
        The Angel Next Door Spoils Me Rotten EP07
        The Angel Next Door Spoils Me Rotten EP08
        The Angel Next Door Spoils Me Rotten EP09
        The Angel Next Door Spoils Me Rotten EP10
```


***


# Compile

**Usage**

```
bilibili_extractor_cli compile [OPTIONS] <INPUT> <OUTPUT>
```

**Arguments**

| Arguments | Description |
| :-------: | ----------- |
| `<INPUT>` | The download directory taken from Bilibili. |
| `<OUTPUT>` | The directory where to place compiled Anime from Bilibili. |

**Options**

| Options | Usage | Default | Description |
| :-----: | :---: | :-----: | ----------- |
| `-c` or `--copy` | `-c` | `false` | Copy compiled files instead of moving. |
| `-l` or `--language` | `-l <LANGUAGE>` | `"en"` | The language of the subtitle to be compiled with the episode. |
| `--use-hard-subtitle` | `--use-hard-subtitle` | `false` | Burn the subtitle into the video. This will improve the performance of media servers if you ever use one. But subtitles cannot be turned off if this is used. Compilation will also take longer. |

**Sample Output**

```
✔ Compiled The Angel Next Door Spoils Me Rotten EP01!
✔ Compiled The Angel Next Door Spoils Me Rotten EP02!
✔ Compiled The Angel Next Door Spoils Me Rotten EP03!
✔ Compiled The Angel Next Door Spoils Me Rotten EP04!
✔ Compiled The Angel Next Door Spoils Me Rotten EP05!
✔ Compiled The Angel Next Door Spoils Me Rotten EP06!
✔ Compiled The Angel Next Door Spoils Me Rotten EP07!
✔ Compiled The Angel Next Door Spoils Me Rotten EP08!
✔ Compiled The Angel Next Door Spoils Me Rotten EP09!
✔ Compiled The Angel Next Door Spoils Me Rotten EP10!
```
