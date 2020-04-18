
Parent components are components capable of holding other components (children). They typically don't render anything on their own and are only there to serve as a grouping and way to transform/rotate/animate groups of model components that are otherwise static.

< [Back to Component Types](https://github.com/MineLittlePony/Mson/wiki/Component-Types)

# Cuboid (`mson:compound`)

`Haschildren`, `Rotateable`, `Texturable`, `Nameable`

Default type for children: `mson:compound`.

A compound. Serves as the parent to other boxes and compounds. It supports rotations and translations, and is typically needed to build more complex models that can be moved.

## Aliases (Modders)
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

## Attributes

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
