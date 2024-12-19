Modified files inside of MobileUO from ClassicUO base. These are all the files that are NOT symlinked.

* ClassicUO/src/Configuration/
  * Profile.cs
    * public bool UseXBR { get; set; } = false;
    * ReadGumps(): GUMP_TYPE.GT_ASSISTANTMACROBUTTON and GUMP_TYPE.GT_ASSISTANTHOTKEYBUTTON
  * ProfileManager.cs
    * public static System.Action ProfileLoaded;
    * Load(): ProfileLoaded?.Invoke();
  * Settings.cs
    * [JsonProperty("internal_assistant")] public bool EnableInternalAssistant { get; set; } = true;
* ClassicUO/src/Game/
  * CircleOfTransparency.cs
    * public static void Dispose() function added
  * GameCursor.cs
    * GameCursor(): commented out  if (pixels != null && pixels.Length != 0) block
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
    * public void Dispose() function added
  * World.cs
    * Clear(): Land.Dispose(); call added
* ClassicUO/src/Game/Data/
  * **NONE**
* ClassicUO/src/Game/GameObjects/
  * DragEffect.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * Land.cs
    * **No changes except white spaces. Convert to symlink**
* ClassicUO/src/Game/GameObjects/Views/
  * AnimatedEffectView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * ItemView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * LightningEffectView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * MobileView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * MovingEffectView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * MultiView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * StaticView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * TileView.cs
    * ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
* ClassicUO/src/Game/Managers/
  * AnimatedStaticsManager.cs
    * Process(): added if logic: if (offset < info->FrameCount && o.index + 0x4000 < static_data.Length)
  * AudioManager.cs
    * StopMusic(): added logic to stop sounds, see block below //NOTE: Also discard sounds
  * AuraManager.cs
    * public static void Dispose() function added
  * UIManager.cs
    * Clear(): added logic to clear - Gumps.Clear(); and for loop on _mouseDownControls to null them
    * public static void Dispose() function added
    * public static Control GetMouseOverControl(Point position) vs private static Control GetMouseOverControl(Point position)
* ClassicUO/src/Game/Map/
  * **NONE**
* ClassicUO/src/Game/Scenes/
  * GameScene.cs
    * Added viewport variables: public static int MinimumViewportWidth = 200; and public static int MinimumViewportHeight = 300;
    * Added joystick variables: public Vector2 JoystickInput; and public float JoystickRunThreshold;
    * Load(): use new MinimumViewportWidth and MinimumViewportHeight variables 
    * Unload(): added dispose for CircleOfTransparency.Dispose();
    * Update(): 
      * Commented out if block: if (UnityEngine.Application.isMobilePlatform == false || UserPreferences.UseMouseOnMobile.CurrentValue == 1)
      * Added joystick if block: if (JoystickInput != Vector2.Zero && UserPreferences.JoystickCancelsFollow.CurrentValue == (int) PreferenceEnums.JoystickCancelsFollow.On)
    * Draw(): //Revert scaling during game scene drawing
    * DrawWorld(): 
      * //NOTE: This extra Clear is important, otherwise hall-of-mirrors effects can happen in areas which are not drawn, such as black tiles surrounding caves
      * Commented out // DrawLights(batcher);
    * DrawLights(): ShaderHueTranslator.GetHueVector vs ShaderHuesTraslator.GetHueVector?
  * LoginScene.cs
    * Unload(): //NOTE: We force the login socket to disconnect in case it hasn't already been disposed
* ClassicUO/src/Game/UI/
  * Tooltip.cs
* ClassicUO/src/Game/UI/Controls/
  * AlphaBlendControl.cs
  * Button.cs
  * ButtonTileArt.cs
  * Checkbox.cs
  * Control.cs
  * GumpPic.cs
  * GumpPicTiled.cs
  * GumpPicWithWidth.cs
  * HitBox.cs
  * HtmlControl.cs
  * ItemGump.cs
  * Line.cs
  * NiceButton.cs
  * ResizePic.cs
  * StaticPic.cs
  * StbTextBox.cs
  * TextureControl.cs
  * WorldViewport.cs
* ClassicUO/src/Game/UI/Gumps/
  * BuffGump.cs
  * Gump.cs
  * HealthBarGump.cs
  * InfoBarGump.cs
  * MiniMapGump.cs
  * ModernBookGump.cs
  * PaperdollGump.cs
  * ResizableGump.cs
  * ShopGump.cs
  * SystemChatControl.cs
  * WorldMapGump.cs
  * WorldViewportGump.cs
* ClassicUO/src/Game/UI/Gumps/CharCreation/
  * NONE
* ClassicUO/src/Game/UI/Gumps/Login/
  * LoginGump.cs
* ClassicUO/src/Input/
  * Keyboard.cs
* ClassicUO/src/Interfaces/
  * NONE
* ClassicUO/src/IO/
  * UOFile.cs
  * UOFileLoader.cs
  * UOFileManager.cs
* ClassicUO/src/IO/Audio/
  * Sound.cs
  * UOMusic.cs
  * UOSound.cs
* ClassicUO/src/IO/Audio/MP3Sharp
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Decoding/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Decoding/Decoders/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Decoding/Decoders/LayerI/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Decoding/Decoders/LayerII/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Decoding/Decoders/LayerIII/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/IO/
  * NONE
* ClassicUO/src/IO/Audio/MP3Sharp/Support/
  * NONE
* ClassicUO/src/IO/Resources/
  * AnimationsLoader.cs
  * AnimDataLoader.cs
  * ArtLoader.cs
  * FontsLoader.cs
  * GumpsLoader.cs
  * HuesLoader.cs
  * LightsLoader.cs
  * MapLoader.cs
  * MultiLoader.cs
  * MultiMapLoader.cs
  * ProfessionLoader.cs
  * SkillsLoader.cs
  * SoundsLoader.cs
  * SpeechesLoader.cs
  * TexmapsLoader.cs
  * TileDataLoader.cs
* ClassicUO/src/Network/
  * PackerHandlers.cs
  * Plugin.cs
* ClassicUO/src/Network/Encryption/
  * NONE
* ClassicUO/src/Renderer/
  * Batcher2D.cs
  * Fonts.cs
  * RenderedText.cs
  * ShaderHueTranslator.cs
    * class renamed internal static class ShaderHueTranslator vs internal static class ShaderHuesTraslator. **Revert back and symlink the file**
    * cascade effect: **revert rename in other files and symlink them if that's the only change**
  * SpriteFont.cs
  * Texture2DCache.CS
  * UOTexture.cs
  * XBREffect.cs
* ClassicUO/src/Renderer/fonts/
  * NONE
* ClassicUO/src/shaders/
  * NONE
* ClassicUO/src/Utility/
  * Exstentions.cs
  * QueuedPool.cs
  * UnsafeMemoryManager.cs
  * ZLib.cs
* ClassicUO/src/Utility/Collections/
  * NONE
* ClassicUO/src/Utility/JSON/
  * NONE
* ClassicUO/src/Utility/Logging/
  * NONE
* ClassicUO/src/Utility/Platforms/
  * NONE
* ClassicUO/src/Utility/StbTextedit/
  * NONE
* ClassicUO/src/Utility/ZLib/
  * NONE