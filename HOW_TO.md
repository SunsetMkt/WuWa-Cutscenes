# How to use these scripts

Read README.md first.

## Requirements

```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
scoop install main/vgmstream
scoop install main/ffmpeg
scoop bucket add games
scoop install games/fmodel
```

## Download unpacked data

You may export ConfigDB from the game, or download the data from GitHub.

### For videos generation

- <https://github.com/Arikatsu/WutheringWaves_Data/blob/3.8/BinData/cgVedio/videodata.json>
- <https://github.com/Arikatsu/WutheringWaves_Data/blob/3.8/BinData/cgVedio/videosound.json>

### For captions generation

- <https://github.com/Arikatsu/WutheringWaves_Data/blob/3.8/Textmaps/zh-Hans/multi_text/MultiText.json>
- <https://github.com/Arikatsu/WutheringWaves_Data/blob/3.8/BinData/cgVedio/videocaption.json>

## Unpack the media resources

[FModel](https://github.com/4sval/FModel) [wuwa-keys](https://github.com/yarik0chka/wuwa-keys)

Export the following folders (as raw files):

- `Client/Content/Aki/Movies`
- `Client/Content/Aki/WwiseAudio_Generated`

<!--
Export the following folders (as properties `json`):

- `Client/Content/Aki/Sequence/LevelA_Seq`
- `Client/Content/Aki/Sequence/LevelB_Seq`

Too big. And the filenames are already in `videodata.json`, though may not the exact name.
-->

## Parse Wwise `.bnk`

[wwiser](https://github.com/bnnm/wwiser) Use the source code instead of released version.

Select `WwiseAudio_Generated`, voice language (if has options other than `en`) and generate `.txtp`.

## Generate `videos_info.json`

Run `gen_videos_info.py`.

## Generate final videos

Run `gen_final_videos_by_info.py`.

## Why Is There a `GirlOnly` Configuration Option?

By default, `GirlOnly` is set to `True`, which means the script only generates cutscene videos featuring the female Rover.

This is a deliberate choice, and there are a few reasons behind it.

First and foremost, I personally dislike and feel uncomfortable with the harem-like experience centered around the male Rover, in which numerous female characters appear to develop romantic or flirtatious interest in him. I find this portrayal confusing and unappealing, and I do not want my own tools to prioritize or conveniently facilitate an experience I have little interest in.

There is also a broader context. Wuthering Waves has a predominantly male-oriented character roster and presentation, while women players are often confronted with misogynistic attitudes and hostility in gaming communities. Their perspectives and preferences are not always given the same consideration as those of male players. In this environment, choosing the female Rover as the default is also a small way of giving priority to a perspective that is otherwise less centered.

This does not mean that I consider the female Rover version inherently feminist, that every male Rover player enjoys a harem fantasy, or that every female player prefers the female Rover. Nor am I trying to prevent anyone from accessing or generating the male Rover version. Player gender, protagonist preference, and sexual orientation are not interchangeable.

I simply want this project to reflect my own preferences and values. I do not want to make a male-Rover-centered harem experience the default output of a tool I maintain. Instead, I choose to make the female Rover version the default.

If you prefer to generate both versions, you can change `GirlOnly` to `False` in `gen_final_videos_by_info.py`. The default is intentional, but it is not a restriction on what you can do with the script.
