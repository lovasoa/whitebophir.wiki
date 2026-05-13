# WBO Translations

WBO is available in multiple languages. The translations are stored in [`server/http/translations.json`](https://github.com/lovasoa/whitebophir/blob/master/server/http/translations.json).
If you feel like contributing to this collaborative project, you can translate WBO into your own language.

## How to add a translation

1. [Log in](https://github.com/login/) to your github account (or [create one](https://github.com/join) if you don't have one yet)
2. Open the [translations page](https://github.com/lovasoa/whitebophir/blob/master/server/http/translations.json)
3. Click the small pencil icon on top of the file <img width="1285" alt="image" src="https://user-images.githubusercontent.com/552629/86618994-17a91280-bfba-11ea-8d22-8ae4998e8aba.png">
4. Select the text starting with `"en" : {` and ending with `},`  <img width="1328" alt="image" src="https://user-images.githubusercontent.com/552629/86619181-648ce900-bfba-11ea-81e6-83cc6721c300.png">
5. Copy-Paste it after the comma <img width="1308" alt="image" src="https://user-images.githubusercontent.com/552629/86619325-a1f17680-bfba-11ea-9d7d-ef5bc50a0461.png">
6. Replace `en` with your [language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
7. Translate messages in quotes on the right of the colon on each line. If your message itself contains quotes, replace them with `\"`. If a message contains tags like `<tag>text</tag>`, translate the `text` inside the tag, but not the name of the `tag` itself. <img width="1310" alt="image" src="https://user-images.githubusercontent.com/552629/86619623-3eb41400-bfbb-11ea-9d7f-26fc5946c58d.png">    
8. Once you are done, click *Propose changes* at the bottom of the page <img width="1258" alt="image" src="https://user-images.githubusercontent.com/552629/86620101-0bbe5000-bfbc-11ea-9d51-a00ed3e14d29.png">
9.  Click *Create Pull Request* <img width="1254" alt="image" src="https://user-images.githubusercontent.com/552629/86620202-39a39480-bfbc-11ea-8c55-aba33d255808.png"> 
10. Click *Create Pull Request* again <img width="952" alt="image" src="https://user-images.githubusercontent.com/552629/86620534-c64e5280-bfbc-11ea-9336-7a7c3345a44f.png">
11. Once your pull request is created, a maintainer will review it, and if everything is okay, it will be merged into WBO and deployed to [wbo.ophir.dev](https://wbo.ophir.dev/)
