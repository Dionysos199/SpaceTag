# SpaceTag

**Spatial messaging, where the place is part of the message.** Mixed reality, Meta Quest, Firebase.

You leave something in a friend's room. They put on their headset and find it there.

We imagine that in the future, messages will be spatial and related to the place where they appear. A vase on the kitchen table says something different from a vase beside the bed. Some messages sit on a piece of furniture you choose. Others take over the whole room.

| A visitor who asks if you need a hug | A bird in the living room |
|---|---|
| [![Watch the fox video](https://i.ytimg.com/vi/nvmsnJ0o4dY/hq1.jpg)](https://www.youtube.com/watch?v=nvmsnJ0o4dY) | [![Watch the bird video](https://i.ytimg.com/vi/mJ5Gl99RLKU/hqdefault.jpg)](https://www.youtube.com/watch?v=mJ5Gl99RLKU) |

*Click to watch the videos. Both scenes were created by Khushi Yadav.*

## Messages you can send

- **Birthday:** a birthday scene with balloons
- **Mother's Day:** flowers and a letter
- **Night sky:** the ceiling opens to the stars
- **Bird:** a bird flies through the room
- **Single gifts:** an object placed on the furniture you choose

## How it works

1. You enter your user name and pick a receiver from the list.
2. You choose a message and, for some gifts, a place in the room.
3. The message is stored in Firebase Firestore.
4. The receiver sees a notification and opens it.
5. The headset already knows the room: walls, ceiling, tables, couch, bed. The gift is placed on the matching surface.

## Where to look in the code

All paths are in `Unity-QuestVisionKit/Assets/`.

| Path | Content |
|---|---|
| `Scripts/SaveSystem.cs` | Users, receiver list and notifications |
| `Scripts/SendMessageHandler.cs` | Sending each type of message to Firestore |
| `Scripts/MessageHandler.cs` | Opening a received message |
| `Scripts/SpawnDynamically.cs` | Placing a gift on the chosen furniture |
| `Scripts/SurfaceSnaper.cs`, `Scripts/AlignToSurface.cs` | Aligning objects to real surfaces |
| `Khushi/Scripts/` | Night sky and flying bird |
| `MothDayAssets/` | Mother's Day flowers |
| `Aayu/` | Birthday balloons |

## Setup

Unity 6 (6000.0.51f1), Meta XR SDK 72 and a Meta Quest headset with a scanned room. You need your own Firebase project with Firestore.

## Team

Made in summer 2025.

| Who | What |
|---|---|
| [Imad El Khechen](https://github.com/Dionysos199) | Project management, networking and Firebase, UX and UI concept, placing gifts on real surfaces |
| Khushi Yadav | Night and bird scenes, UI, text to 3D |
| Felix Jarquin | Mother's Day theme: flower message generator and vase |
| [Aayushi P.](https://github.com/apanchal001) | Birthday theme, UI |

G K Prudhvi R. was part of the team in the early phase.

## Status

A prototype.

## Credits

Built on [QuestCameraKit](https://github.com/xrdevrob/QuestCameraKit) by Roberto Coviello (MIT).

Bird model by [Rukh3D](https://sketchfab.com/3d-models/bird-flying-animation-c221ef6d36024feab16f4f43f4974bbb) on Sketchfab.
