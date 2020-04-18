
# Component

Mson models are typically built out of individual components, starting with a compound that may contain any number of cubes and children. Mods are able to extend Mson with more types of components via the [Mson API](toto). Listed below, however, are the components included by mson by default.

| Name | ID |
|------|---------|
| Cuboid | mson:compound |
| Box | mson:box |
| Plane | mson:plane |
| Planar | mson:planar |
| Cone | mson:cone |
| Slot | mson:slot |
| Quads | mson:quads |

All attributes, unless otherwise specified, for a component are *optional*. They will typically have their default value listed beside them. One common attribute among all components is `type` which you can define yourself, or will otherwise take on a default value determined by its parent.

# Parent Components

## Cuboid (`mson:compound`)

`Haschildren`, `Rotateable`, `Texturable`, `Nameable`

Default type for children: `mson:compound`.

A compound. Serves as the parent to other boxes and compounds. It supports rotations and translations, and is typically needed to build more complex models that can be moved.

### Aliases (Modders)
<details>
<summary>Fabric (Yarn)</summary>
 - ModelPart
</details>
<details>
<summary>Forge (MCP)</summary>
 - ModelRenderer
</details>
<details>
<summary>Blockbench</summary>
 - Group
</details>

### Attributes

| Attribute Name | Attribute Type  | Default Value | Description |
|----------------|-----------------|---------------|-------------|
| `center`       | number[3]       | [0, 0, 0]     | Defines the rotation point, the centre around which this component is rotated. |
| `offset`       | number[3]       | [0, 0, 0]     | An offset applied to all children of this compound. |
| `rotation`     | number_angle[3] | [0, 0, 0]     | Defines the rotation around the centre, in degrees. |
| `mirror`       | boolean[3]      | [f, f, f]     | Defines the XYZ mirroring of this component's textures. |
| `visible`      | boolean         | t             | Whether this component is visible or not. |
| `texture`      | texture         | {inherited}   | Defines the texture u, v, w, and h for this component. #see [Texturing under Mson](todo) for more details. |
| `name`         | text            | {none}        | If given, this component will be made available to the model code at runtime by this name. |
| `cubes`        | Box[*]          | []            | A list of boxes or box-compatible components to display inside this compound.
| `children`     | Component[*]    | []            | A list of other components (typically other `Compound`s to nest inside this component. |

# Child Components

## Box (`mson:box`)

`Texturable`

A cube. Creates a single cube to render for a model. What else would you expect?

### Aliases (Modders)
<details>
<summary>Fabric (Yarn)</summary>
 - ModelPart.Cuboid
</details>
<details>
<summary>Blockbench</summary>
 - Cube
</details>

### Attributes

| Attribute Name | Attribute Type  | Default Value | Description |
|----------------|-----------------|---------------|-------------|
| `from`         | number[3]       | [0, 0, 0]     | The starting point (lower XYZ) of the cube. |
| `size`         | number[3]       | [0, 0, 0]     | The XYZ dimensions of the cube. |
| `texture`      | texture         | {inherited}   | Defines the texture u, v, w, and h for this component. #see [Texturing under Mson](todo) for more details. |
| `stretch`      | number[3]       | {inherited}   | The XYZ stretch factor. The box will be expanded along each axis as determined by this value. |
| `mirror`       | boolean         | {inherited}   | Determines whether the X texture coordinates are mirrored for this box. Used in entities to reflect the left/right legs, for instance. |

## Plane (`mson:plane`)

`Texturable`

Similar to a cube, but only renders one face.

## Aliases (Modders)
There is no equivalent to this in vanilla or blockbench, sorry.

### Attributes

| Attribute Name | Attribute Type  | Default Value | Description |
|----------------|-----------------|---------------|-------------|
| `position`     | number[3]       | [0, 0, 0]     | The starting point (lower XYZ) of the plaane. similar to a cube's `from` parameter. I get it. It's inconsistent, okay? |
| `size`         | number[2]       | [0, 0]        | The width and height of the plane. |
| `texture`      | texture         | {inherited}   | Defines the texture u, v, w, and h for this component. #see [Texturing under Mson](todo) for more details. |
| `mirror`       | boolean[3]      | {inherited}   | Defines the XYZ mirroring of this component's textures. |
| `stretch`      | number[3]       | {inherited}   | The XYZ stretch factor. The box will be expanded along each axis as determined by this value. |
| `face`         | facing          | {required}    | The direction this plane is facing. Determines its orientation as well is which side of the face points "up". #See [Facing](toto) for more details. |

