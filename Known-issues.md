Many issues related NVIDIA GameStream's limitations, please check [GeForce forum][forum]

[forum]: https://forums.geforce.com/default/board/153/gamestream

## Cannot control on some games
Most games can works controller if they support that. But very limited games cannot work on the stream.
But NVIDIA GameStream only support `xinput`, but these games only support `DirectInput`.

Relasted:
- Control for games that use directinput instead of xinput [#][1-1]
- Why do some games not detect the controller? [#][1-2]
- No controls on some games? [#74][#74]

If you want to remote control these game, please check with xinput wrappers like [x360ce][x360ce] and [XInput Plus][xinput-plus]

[1-1]: https://forums.geforce.com/default/topic/601517/control-for-games-that-use-directinput-instead-of-xinput/
[1-2]: https://forums.geforce.com/default/topic/882613/why-do-some-games-not-detect-the-controller-/
[#74]: https://github.com/xyzz/vita-moonlight/issues/74

[x360ce]: http://www.x360ce.com
[xinput-plus]: https://sites.google.com/site/0dd14lab/xinput-plus
