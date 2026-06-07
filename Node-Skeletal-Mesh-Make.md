<img width="100%" src="https://github.com/user-attachments/assets/52fca00a-179f-42d0-9991-ab35a58b16c0" />


Builds a Mutable Skeletal Mesh from Mesh Sections. Each input pin represents a LOD and takes that LOD's Mesh Sections; use the **+** button to add more LOD inputs. The assembled Skeletal Mesh is provided on the output.

Connected LODs will be automatically propagated to higher LODs pins, even if they are not connected. Given the top node as an example the following LODs will be propagated:

|**Pin** | Connected | Propagated LODs          |
|--------|-----------|--------------------------|
| LOD 0  | A LOD N   | A LOD N                  |
| LOD 1  |           | A LOD N + 1              |
| LOD 2  | B LOD M   | A LOD N + 2, B LOD M     |
| LOD 3  |           | A LOD N + 3, B LOD M + 1 |