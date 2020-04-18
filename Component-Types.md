
# Component

Mson models are typically built out of individual components, starting with a compound that may contain any number of cubes and children. Mods are able to extend Mson with more types of components via the [Mson API](toto). Listed below, however, are the components included by mson by default.

| Name | ID |
|------|---------|
| Cuboid | [mson:compound](https://github.com/MineLittlePony/Mson/wiki/Parent-Components#cuboid-msoncompound) |
| Planar | [mson:planar](https://github.com/MineLittlePony/Mson/wiki/Parent-Components#planar-msonplanar) |
| Slot | [mson:slot](https://github.com/MineLittlePony/Mson/wiki/Advanced-Components#slot-msonslot) |
| Box | [mson:box](https://github.com/MineLittlePony/Mson/wiki/Child-Components#box-msonbox) |
| Plane | [mson:plane](https://github.com/MineLittlePony/Mson/wiki/Child-Components#plane-msonplane) |
| Cone | [mson:cone](https://github.com/MineLittlePony/Mson/wiki/Child-Components#cone-msoncone) |
| Quads | [mson:quads](https://github.com/MineLittlePony/Mson/wiki/Advanced-Components#quads-msonquads) |

All attributes, unless otherwise specified, for a component are *optional*. They will typically have their default value listed beside them. One common attribute among all components is `type` which you can define yourself, or will otherwise take on a default value determined by its parent.
