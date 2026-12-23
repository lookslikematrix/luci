# 2.0.11

* Improve voxel calculation by setting `edge_factor` to `1.01` instead of `2.0`.

* Upgrade dependencies.

# 2.0.3

* Upgrade dependencies.

# 2.0.2

* It is now possible to set `x`, `y` and `z`.

    I set now the property instead of the element of the dict.

    `position.x` instead of `position["x"]`.

# 2.0

* Upgrade `miney` to `0.5.8`.

    This connect `luci` directly to the luanti server.

# 1.3

* Add `info` to get players location.

# 1.2

* Add `-x`, `-y` and `-z` to `build`.

    This gives you the freedom to build wherever you want.

* Default of model building is not (0, 0, 0) anymore. It builds now at the players position.

# 1.1

* Add `blocks` command to get possible block types.

* Add `--block-type` parameter for building with a specific block-type.

# 1.0

* `build` and `erase` command.
