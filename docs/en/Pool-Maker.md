# Pool Maker

Pool Maker builds an ISOBUS object pool (`.iop`) from a project and validates it. The statements on this page come from the Pool Maker development, where they have been checked against the program code. Details, installation and usage are in the public repository: [pool-maker](https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/pool-maker).

## JVER.xml

The file `JVER.xml` lies next to the `.jvp`. Pool Maker reads from it:

- the dimensions of mask and softkeys (`MaskWidth`, `MaskHeight`, `KeyWidth`, `KeyHeight`): they always come from `JVER.xml` if it is present. `[display]` in `poolmaker.toml` applies only if `JVER.xml` is missing and does not override it.
- the arrangement of the softkeys: here the entries under `[softkeys]` in `poolmaker.toml` take precedence. `JVER.xml` only supplies what is missing there.

If the dimensions are missing completely, the build aborts. The message says (in German): "Die Masse von Maske und Softkeys fehlen. Sie stehen in der JVER.xml neben dem Projekt oder in der poolmaker.toml unter [display]" (the dimensions of mask and softkeys are missing; they are in the JVER.xml next to the project or in poolmaker.toml under [display]). The user interface then assumes 480x480 (mask) and 80x80 (softkeys) and warns.

The `JVER.xml` therefore belongs in Git. In `4diac_training1` it has been checked in on `main` since PR #495; before that it was in `.gitignore`.

## poolmaker.toml

The file `poolmaker.toml` also lies next to the `.jvp`. It contains only Pool Maker settings and is optional.

| Section | Keys | Meaning |
| :------ | :--- | :------ |
| `[display]` | `mask_width`, `mask_height`, `key_width`, `key_height` | Substitute for the dimensions if `JVER.xml` is missing |
| `[softkeys]` | `real`, `navigation`, `virtual`, `place`, `per_line` | Softkey settings |
| `[terminal]` | `file` | Terminal setting |
| `[[4diac]]` | `folder`, `name`, `package` | one section per target folder; the build creates the `.gcf` there |

The sections `[softkeys]` and `[terminal]` are set in the user interface under the project settings, not by hand. For `[[4diac]]` the folder must already exist, otherwise the build aborts.

## Message "Unbekannter Objekttyp" (unknown object type)

Example: "Unbekannter Objekttyp 99 (ID 25185) bei Offset 40174".

Object types only exist from 0 to 48, so the number shown is not a real type. The length of an object before it differs from ISO 11783-6, and from there on the data is read shifted. The offset shown is the place where it becomes noticeable, not the cause.

Examples of differing lengths from test pools:

- Graphics Context: cursor X/Y with 4 instead of 2 bytes each (Table B.59)
- Colour Palette: 1 instead of 2 bytes for the number of colours (Table B.73)
- Working Set Special Controls: without the length field (Table B.78)

Remedy: rebuild the pool from the project with Pool Maker and validate it:

```text
python -m poolmaker.validate Pool.iop --vt 4
```

See also [Invalid Object Pools](Ungueltige_Pools.md).
