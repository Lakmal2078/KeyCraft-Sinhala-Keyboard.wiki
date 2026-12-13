## Debug APK එක සෑදීම

JDK 17, Android SDK Platform 36, Build Tools 36.0.0 සහ Python 3 සකසන්න. SDK එක සොයාගත නොහැකි නම් Android Studio තුළ SDK පිහිටීම සකසන්න.

```sh
git clone --recurse-submodules https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard.git
cd KeyCraft-Sinhala-Keyboard
./gradlew assembleDebug
```

දැනටමත් clone කර ඇත්නම් repo එක තුළ `git submodule update --init --recursive` ධාවනය කර `vendor/cdict` ලබාගන්න.

APK ගොනුව ලැබෙන්නේ `build/outputs/apk/debug/KeyCraft-Sinhala-Keyboard-debug.apk` වෙතයි.

## සිංහල ශබ්දකෝෂයට දායක වීම

[කෙටුම්පත් ලැයිස්තුව](https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard/blob/main/docs/sinhala-vocabulary-review-draft.tsv) තුළ යෝජනා තබන්න. අක්ෂර වින්‍යාසය හා බෙදාහැරීමේ අවසරය සමාලෝචනයෙන් පසු අනුමත පේළි [si_reviewed.tsv](https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard/blob/main/srcs/dictionaries/si_reviewed.tsv) වෙත එක් කරන්න. මූලාශ්‍රය, බලපත්‍රය හා සමාලෝචන යොමුව සටහන් කරන්න. ජනනයට ඇතුළත් වන්නේ `APPROVED` පේළි පමණයි.

```sh
python3 gen_sinhala_dict.py
python3 gen_sinhala_dict.py --check
python3 scripts/run_sinhala_python_tests.py
./gradlew testDebugUnitTest
```

TSV වෙනස සහ ජනනය කළ ගොනු එකම pull request එකට එක් කරන්න.

[සිංහල ආදාන පද්ධතිය](https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard/blob/main/docs/SINHALA_ARCHITECTURE.md) · [යෝජනා පරීක්ෂණ](https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard/blob/main/docs/SINHALA_TOP3_BENCHMARK.md) · [දායකත්ව උපදෙස්](https://github.com/Lakmal2078/KeyCraft-Sinhala-Keyboard/blob/main/CONTRIBUTING.md)
