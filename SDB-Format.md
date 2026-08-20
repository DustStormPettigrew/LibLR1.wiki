# SDB — Scene Node Hierarchy

SDB stores named scene nodes used by animated models. The matched `GolSceneNode` loader identifies these as nodes rather than a skeleton-only bone abstraction.

## Grammar

| Token | Canonical LibLR1 property | Type |
|---|---|---|
| `0x27` | `Nodes` | `Dictionary<string, SDB_Bone>` |

Each node body may contain:

| Token | Canonical property | Type | Meaning |
|---|---|---|---|
| `0x28` | `Position` | `LRVector3` | Node position |
| `0x29` | `Rotation` | `LRQuaternion` | Node quaternion rotation |
| `0x2A` | `ParentNodeName` | string | Optional parent-node lookup name; absence denotes a root |

`HasParentNode` exposes explicit parent presence. The older `Bones`, `Transform`, `HasParent`, and `ParentBone` names remain available but are marked `[Obsolete]` for downstream migration.

## Read/Write Support

LibLR1 preserves the compact vector/quaternion shapes used by shipped files. The ten-corpus matrix discovered, parsed, wrote, and byte-identically reproduced 2,223 SDB files with zero failures. The matched executable has no SDB writer, and native edited-name limits remain an evidence gap.

---

*[Back to Home](Home)*
