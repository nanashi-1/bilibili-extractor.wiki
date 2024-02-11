1. Download anime using Bilibili.

![Screenshot_20240211_092456_BiliBili](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/8588e0cf-0a58-4bb7-939c-e87259b717bc)

2. Transfer the files to your PC. It is located in `/storage/emulated/0/Android/data/com.bstar.intl/download`(*transfer the entire `download` folder*).

> [!NOTE]
> If you do this directly in Android using Termux, you don't need to transfer your files.
3. Run `bilibili_extractor_cli compile <download_directory> Anime`. Remember to replace `<download_directory>` with the directory of your transferred files.

4. Navigate to the `Anime` folder. This will contain all the extracted and compiled Anime.