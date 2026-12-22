VASUSTERN BATTLE ROYALE — Unity Starter Source
================================================

यह एक ORIGINAL starter project है: third-person movement, online player
networking scaffold, server-side bot movement, collectible supplies और
shrinking safe zone. इसमें guns, ammunition या real-world weapon mechanics
नहीं हैं; gameplay को fictional survival/tag-arena style रखा गया है.

IMPORTANT:
- यह पूरा 100-player production game या ready-made APK नहीं है.
- पहले 2-player online test + कुछ bots से शुरुआत करें.
- 100-player hosting के लिए dedicated authoritative server, matchmaking,
  load testing, moderation, security और ongoing hosting budget चाहिए.
- Unity Editor Android फोन पर नहीं चलता. APK बनाने के लिए Windows/macOS/Linux
  computer पर Unity Hub + Unity Editor चाहिए. Android phone testing के लिए है.

Recommended editor: Unity 6 (6000.x)
Packages: Netcode for GameObjects, Unity Transport, AI Navigation (optional)

SETUP
1. Unity Hub में Unity 6 install करें.
2. Modules: Android Build Support, Android SDK & NDK Tools, OpenJDK चुनें.
3. नया 3D (Core) project बनाएं: VASUSTERN_BATTLE_ROYALE.
4. इस ZIP के Assets/Scripts folder को अपने project के Assets folder में copy करें.
5. Edit > Project Settings > Player > Other Settings > Active Input Handling को Both रखें (इस starter के keyboard test controls के लिए).
6. Window > Package Manager > Unity Registry से install करें:
   - Netcode for GameObjects
   - AI Navigation (bots के NavMesh के लिए)
6. Scene में Plane, कुछ Cube obstacles और Capsule player बनाएं.
7. Player पर CharacterController, NetworkObject, NetworkTransform,
   NetworkPlayerController लगाएं. NetworkTransform में authority settings
   को NGO version के अनुसार server/owner-authority test करें.
8. NetworkManager object बनाएं; NetworkManager और UnityTransport components
   लगाएं. Player prefab को Network Prefabs list में register करें.
9. NetworkManager में Player Prefab assign करें.
10. Bot prefab पर NavMeshAgent + BotWander लगाएं. NavMesh bake करें.
11. SafeZone object पर SafeZoneController लगाएं.
12. Supply prefab पर trigger Collider + SupplyPickup लगाएं.
13. Play mode में Host/Client test करें. Multiplayer Play Mode package से
    local virtual clients test कर सकते हैं.

ANDROID APK
1. File > Build Profiles > Android > Switch Platform.
2. Player Settings: Package Name com.vasustern.battleroyale
3. Build Profiles में Scenes In Build में अपनी scene add करें.
4. Build चुनें और APK save करें.
5. APK को अपने Android phone में transfer करके install करें.
   (पहले अपने phone की security settings और app permissions समझ लें.)

NOTE:
Scripts starter examples हैं. Scene, prefabs, UI, animation, map art, server
deployment और full match flow को Unity Editor में जोड़ना होगा.
