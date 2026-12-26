Original translators: 太阳少年汉化组

Modifications: Suisenn

Acknowledgements: DeepSeek

Special thanks: TGB, 逆转ACE

----------------------------------------------------------------

## Foreword

The Boktai series took the bold step of interacting with real-world sunlight in real time, which was genuinely novel at the time.

In the early days, however, technical limitations meant that emulator support for the solar sensor was far from complete. At that time, both in China and overseas, the usual approach was a sunlight patch: players used a button combination to adjust the sunlight intensity manually in place of real sunlight detection, so that they could play Boktai normally.

As time went on, emulators gained the ability to read the solar sensor. The original game can therefore now be played without a sunlight patch. In Japan, the United States and Europe, official cartridges were released locally, so players there could easily enjoy the original, unpatched experience. In China, however, no official Chinese release was ever issued, and the versions in circulation are all fan translations.

At the time, technical limitations meant that sunlight-patched versions dominated demand, whereas versions without the sunlight patch gradually faded into obscurity because demand for them was low. Now that technology has improved, interest in restoring the solar-sensor mechanic has grown, yet there is no Chinese-translated version without the sunlight patch to be found.

As for the Chinese translations, the first game went through a great many iterations in China. TGB produced the first Chinese translation from the Japanese ROM dumped by Eurasia小组; TGB then worked with 逆转ACE on a second translation from the Japanese ROM dumped by ‘Rising Sun小组’; the two groups later collaborated on a third. Given my limited abilities, I cannot establish the dates of those three translations. Later, on 12 July 2016, the 太阳少年汉化组 fixed bugs in TGB's translation; and on 1 April 2019 it started afresh from the original Japanese ROM and released a completely new Chinese translation. The Chinese text I have used is that version.

A Bilibili uploader named ‘[卧看微尘](https://space.bilibili.com/67969673)’ has independently produced patch packages that undo the sunlight patch for all three games: ‘Boktai: The Sun Is in Your Hand’, ‘Boktai 2: Solar Boy Django’ and ‘Shin Bokura no Taiyō: Gyakushū no Sabata’ (Boktai 3: Sabata's Counterattack). Until now, however, I had not known that someone else had done the same thing.

With the help of the artificial intelligence, all I have done is remove the Boktai's sunlight patch, correct the passages concerning the sunlight patch in the translated base text, and supply a Chinese translation patch that starts directly from the original Japanese ROM.

太阳少年汉化组 also changed the button mapping in the first game. In the original, START pauses the game and SELECT opens the menu; the group swapped the two. Anyone who is used to the first game and has not played the later entries would probably find this awkward. I have therefore also provided a patch that swaps the buttons back.

I have also made a patch package of 太阳少年汉化组's original sunlight-patched release. I offer my highest respect to everyone in the group.

‘May the Sun be with you!’

## What each patch does

Patches whose names begin with `boktai1` are intended for the original Japanese version. The checksums of the original Japanese ROM are listed in the table below:

| Checksum | Value |
| --- | --- |
| CRC32 | `a09c0807` |
| MD5 | `9f1c1202ed1d856c5836cee6818a171e` |
| SHA-1 | `c51ad84e9403db94cd18a14ac72f8367b52a0d7f` |

Here, the `trcn` suffix identifies patches that apply the revised translation based on the 太阳少年汉化组 20190401 translation. The appended `solarpatch` means that the sunlight patch is applied; `swapkey` means that the SELECT and START buttons are swapped.

Patches whose names begin with `boktai1c` are intended for the original Chinese version released by 太阳少年汉化组 on 1 April 2019. The checksums of that original translated ROM are listed in the table below:

| Checksum | Value |
| --- | --- |
| CRC32 | `674fc7b0` |
| MD5 | `a7f02e352087fce60402d1e71856b0e3` |
| SHA-1 | `59f31425729d157ed94abbd26a693baf55ed1ab0` |

Here, the further suffix `origsolar` means that the sunlight patch is undone (in other words, it is a ‘reverse sunlight patch’); `keyrestore` means that the SELECT and START buttons are restored to the original Japanese mapping.

The complete `boktai1_trcn_solarpatch_swapkey` patch can turn the original Japanese ROM into exactly the original fan-translated release.

Each patch is provided in both IPS and BPS formats.