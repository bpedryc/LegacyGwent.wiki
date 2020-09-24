## Localization

<p>
The code for game localization is mainly in <b>Cynthia.Unity.Card/Assets/Script/Localization</b>:</p>
<p>
<b>LocalizationService</b> is a singleton that holds references to <b>AudioLocalization</b> and <b>TextLocalization</b> objects
</p>
<p>
In a folder <b>SceneTranslating</b> there is code responsible for translating GameObjects set up in Unity Editor
</p>

## ResourceManagement
<p>
The code responsible for resource/file management of the game locales is located in <b>Cynthia.Unity.Card/Assets/Script/ResourceManagement</b>
</p>
<p>
By default, locales are loaded by Unity's <a href="https://docs.unity3d.com/ScriptReference/Resources.html">Resources</a> from <b>Assets/Resources/Locales</b> folder, unless the server GwentMap is of a newer version then client's GwentMap - then locales are downloaded from the server into <b>StreamingFile</b> folder and loaded into <b>TextLocalization</b> by its <b>ILocalizationResourceHandler</b>
</p>
