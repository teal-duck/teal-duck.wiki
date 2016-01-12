1. Run hiero in eclipse (teal-duck-desktop/Gradle Dependencies/gdx-tools-1.7.1.jar/com.badlogic.gdx.tools.hiero, right-click -> Run As... -> Java Application)

2. Pick font/size/etc.

3. File -> Save BMFont files (text)...  Save in "teal-duck/core/assets/fonts"

4. Add new font to "com.tealduck.game.AssetLocations" by adding .fnt AND .png filepaths

5. Load font with following code: `BitmapFont font = new BitmapFont(Gdx.files.internal(AssetLocations.FONT_LOC), Gdx.files.internal(AssetLocations.FONT_LOC_PNG), false);`