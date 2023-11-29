## Building instruction memo

```bash
git clone -b master https://github.com/rism-digital/MuseScore
cd MuseScore
mkdir applebuild
cd applebuild
cmake .. -GXcode -DMUE_COMPILE_BUILD_MACOS_APPLE_SILICON=1
open mscore.xcodeproj
```

Select "Manually Manage Schemes"

![image](https://github.com/rism-digital/MuseScore/assets/689412/d6c00ace-8082-4ded-bde0-35b8faec13e1)

Select "mscore" (the only one needed)

![image](https://github.com/rism-digital/MuseScore/assets/689412/f68aeed8-ec73-4b2a-8177-9a40d074429c)

Build and run with `Command-R`

