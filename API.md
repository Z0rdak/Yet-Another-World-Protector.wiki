# YAWP API

The YAWP API is a way to interact with the mod and its features. It is designed to be used by other mods to interact with the regions and flags of YAWP.

The API is still in development and will be expanded over time. If you have any suggestions or ideas for the API, feel free to open an issue on [GitHub](https://github.com/Z0rdak/Yet-Another-World-Protector/issues) or share your idea in the **#suggestions** channel on [Discord](https://discord.com/invite/d7hArKCUtm).

**Note: An example project using the YAWP API will be released soon.**

# Events

The API provides a way to interact with the mod through events. The events are fired at different stages of the region management cycle and flag checks. They can be used to manipulate the outcome of the checks or to cancel them entirely.
***
## Flag checks

### FlagCheckEvent 

This event is fired before a flag is checked. It can be canceled and in the progress can be used to cancel the flag check entirely.

*Forge implementation*
```java
@SubscribeEvent
public static void onFlagCheck(FlagCheckEvent flagCheck) {
}
```

### FlagCheckResult 

This event is fired after a flag check. It can be used to manipulate the outcome of the flag check. This event cannot be canceled.

*Forge implementation*
```java
@SubscribeEvent
public static void onFlagResult(FlagCheckResult result) {
}
```
***
## Region events

**Disclaimer**: The described events are currently just a way to interact with the mod. You will be able to manipulate the region properties with this. **But** be sure you know what you are doing. 

There is no cohesive/consistent API for region management, yet. There is no validation of the changes you make. If you break something, you may break your region definitions entirely.

### Create region event 
This event is fired when a region is created. It can be used to manipulate the region creation process. It can be canceled to prevent the region from being created.

*Forge implementation*
```java
@SubscribeEvent
public static void onRegionCreation(RegionEvent.CreateRegionEvent event) {
}
```

### Delete region event 

This event is fired when a region is deleted. It can be used to manipulate the region deletion. It can be canceled to prevent the region from being deleted.

*Forge implementation*
```java
@SubscribeEvent
public static void onRegionDeletion(RegionEvent.RemoveRegionEvent event) {
}
```

### Region area update event 
This event is fired when a region area is updated. It can be used to manipulate the region update process. It can be canceled to prevent the region from being updated.

*Forge implementation*
```java
@SubscribeEvent
public static void onRegionAreaUpdate(RegionEvent.UpdateArea event) {
}
```

### Region rename event
This event is fired when a region area is updated. It can be used to manipulate the region update process. It can be canceled to prevent the region from being updated.

*Forge implementation*
```java
@SubscribeEvent
public static void onRegionRename(RegionEvent.RenameRegion event) {
}
```