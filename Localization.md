## How does it work?

<p>
The localization system is designed so that even a user with no programming knowledge can easily add or modify available game translations. Those are located in <b>Cynthia.Unity.Card/Assets/Resources/Locales</b>. The <b>config.json</b> file is necessary for the system to work properly. Inside there are informations about available game locales - language display names and language locale file names. If you want to add a new language, you add an entry to the <b>config.json</b> file and then add a file with the new language locales in <b>Locales</b> folder. You do not need any additional code. (The same goes for the server)
</p>
<p>
To see how a locale file is structured check out for example the <b>en.json</b> or <b>cn.json</b> files.
</p>

## Localization code
<p>
The code for game localization is mainly in <b>Cynthia.Unity.Card/Assets/Script/Localization</b>:</p>
<p>
<b>LocalizationService</b> is a singleton that holds references to <b>AudioLocalization</b> and <b>TextLocalization</b> objects
</p>
<p>
In a folder <b>SceneTranslating</b> there is code responsible for translating GameObjects set up in Unity Editor
</p>

## ResourceManagement code
<p>
The code responsible for resource/file management of the game locales is located in <b>Cynthia.Unity.Card/Assets/Script/ResourceManagement</b>
</p>
<p>
By default, locales are loaded by Unity's <a href="https://docs.unity3d.com/ScriptReference/Resources.html">Resources</a> from <b>Assets/Resources/Locales</b> folder, unless the server GwentMap is of a newer version then client's GwentMap* - then locales are downloaded from the server into <b>StreamingFile</b> folder and loaded into <b>TextLocalization</b> by its <b>ILocalizationResourceHandler</b>
</p>
<p><i>
*Actually the logic goes like this: If the GwentMap version on the server is different to the GwentMap version on the client and you don't have the files downloaded - download them; otherwise check if a new version was released from the last time you downloaded files - if yes, download them again
</i></p>
