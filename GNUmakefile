include $(GNUSTEP_MAKEFILES)/common.make

APP_NAME = Billiards

Billiards_OBJC_FILES = \
	Billiards/main.m \
	Billiards/AppDelegate.m \
	Billiards/Ball.m \
	Billiards/BilliardsView.m \
	Billiards/GameRules.m \
	Billiards/GameState.m \
	Billiards/NewGameController.m \
	Billiards/PhysicsEngine.m \
	Billiards/SoundEffects.m \
	Billiards/Table.m

# The app icon is the one in the Xcode asset catalog, installed as is so
# both builds share one image.
Billiards_RESOURCE_FILES = \
	Billiards/billiard_table.png \
	Billiards/Assets.xcassets/AppIcon.appiconset/AppIcon-256.png

Billiards_APPLICATION_ICON = AppIcon-256.png

Billiards_OBJCFLAGS = -I./Billiards

include $(GNUSTEP_MAKEFILES)/application.make
