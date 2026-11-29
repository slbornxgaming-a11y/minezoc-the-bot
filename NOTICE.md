# Notice

The fake-player technique used here (a `ServerPlayer` subclass with a dummy network
connection, a replaced packet listener, and a tick-driven action pack) follows the
approach pioneered by **Carpet Mod** by gnembon (https://github.com/gnembon/fabric-carpet),
which is licensed under the MIT License. Code in `bot/` was written for this mod with
Carpet's 1.21.11 sources used as an API reference, and a few short constructs
(for example the `PlayerList` mixin targets) are adapted from it.

Carpet Mod, MIT License, Copyright (c) gnembon and contributors.

MineZoc The Bot is an independent mod and is not affiliated with HeroBot or Carpet.
