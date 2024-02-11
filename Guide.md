# Linux

> [!TIP]
> GNOME is used in this guide but you can use any desktop environment or tiling window manager.

1. Download the Anime using Bilibili.

![Screenshot_20240211_092456_BiliBili](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/25b039c3-70f8-41dd-aee6-4e1251cd3b92)

2. Locate `/storage/emulated/0/Android/data/com.bstar.intl/download/`.

![Screenshot from 2024-02-11 18-43-41](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/327e9b40-05d3-4913-b096-2eaf34a49e80)

3. Copy this folder to another directory.

![Screenshot from 2024-02-11 18-47-17](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/6a39c0c6-d56f-4e7d-8f3e-d97bb25090c2)

4. Open the terminal and `cd` to the directory where you pasted the `download` folder. Then run `bilibili_extractor_cli compile download Anime`.

![Screenshot from 2024-02-11 18-55-13](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/a47e025b-815a-422c-acff-55e1d9062f7a)

5. Enjoy!

![Screenshot from 2024-02-11 18-57-19](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/4c2395ed-abeb-442a-b8af-8d9c637ccbc5)

***

# Android (Rooted)

> [!TIP]
> You can use [ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver) to copy the `download` folder to another directory if you don't have root.

1. Download the Anime using Bilibili.

![Screenshot_20240211_092456_BiliBili](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/e65c2a71-114a-4bef-b2d8-e695dc0b7132)


2. Open Termux and run `su -c cp -r /storage/emulated/0/Android/data/com.bstar.intl/download /storage/emulated/0/Movies`.

![Screenshot_20240211_192133_Termux](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/7f987b7d-0208-4d1e-a61f-a3f5322f4dea)


3. Run `cd /storage/emulated/0/Movies`.

![Screenshot_20240211_193844_Termux](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/87e407e0-1454-4f56-9409-3c029277bc12)


4. Run `bilibili_extractor_cli compile download Anime`.

![Screenshot_20240211_193923_Termux](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/931f6348-d1ae-452c-a0de-6975cf520553)


5. Enjoy!

![Screenshot_20240211_194025_My Files](https://github.com/nanashi-1/bilibili-extractor/assets/54083498/d6155b84-e379-4d7d-b027-c5d24daecb4d)
