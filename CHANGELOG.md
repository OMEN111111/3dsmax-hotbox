# Changelog

All notable changes to **MaxHotbox** will be documented in this file.

## [0.1.6] - 2026-12-09 (Beta Update)

### Added
- **操控中心 (`Transform Center`) 全面增强与多入口直达**：
  - 将 `操控中心`（**使用轴点中心** / **使用选择中心** / **使用变换坐标中心**）升级为独立一级功能面板，并集成 **使用工作轴 (`Use Working Pivot`)**、**编辑工作轴 (`Edit Working Pivot`)**、**重置工作轴** 与 **参考坐标系** 联动。
  - 新增支持**底部扩展列表 (`extra_items`) 悬停展开二级子菜单 (`▸`)** 与防回弹锁定，现在在普通 **右键 (`RMB`)**、`Ctrl+Shift+右键`、`Shift+右键 -> 枢轴与操控中心` 及 **五区全局热盒南区** 均可一步直达操控中心。
- **深度整合 3ds Max 常用 Alt / Shift / Ctrl 四元菜单命令（按工作流归类重构，不照搬，跳过 Alt 设置区）**：
  - **参考坐标系子菜单 (`submenu_coordsys`，整合自 Alt · 坐标)**：覆盖全部 8+1 坐标系——局部 (`Local`)、局部对齐 (`Local Aligned`)、世界 (`World`)、父对象 (`Parent`)、视图 (`View`)、屏幕 (`Screen`)、工作轴 (`Working`)、万向节 (`Gimbal`) 及栅格 (`Grid`)。
  - **冻结变换与姿势子菜单 (`submenu_transform_freeze`，整合自 Alt · 变换与姿势)**：新增 **变换归零 (`Transform to Zero`)**、**旋转归零 (`Rotation to Zero`)**、**冻结变换 (`Freeze Transform`)**、**冻结旋转 (`Freeze Rotation`)**，以及 **设置/采用蒙皮姿势 (`Skin Pose`)** 与 **设置/采用首选角度 (`Pref Angles`)**。
  - **对齐与测量子菜单 (`submenu_align`，整合自 Shift · 对齐)**：新增 **对齐 (`Align...`)**、**法线对齐 (`Normal Align...`)**、**对齐到视图 (`Align to View`)**、**对齐摄影机 (`Align Camera`)**、**放置高光 (`Place Highlight`)** 及 **两点测距 (`Measure Distance`)**。
  - **捕捉与切换子菜单 (`submenu_snap`，整合自 Shift · 捕捉切换)**：整合对象捕捉开关 (`S`)、角度捕捉 (`A`)、**栅格点 / 轴心 / 顶点 / 端点 / 中点 / 边或线段 / 面** 捕捉切换、捕捉轴约束、捕捉到冻结对象与栅格和捕捉设置。
  - **FFD 自由变形子菜单 (`submenu_modifiers_ffd`) 与变形/拓扑扩展（整合自 Ctrl · 变形与常用修改器）**：将 `FFD 2x2x2 / 3x3x3 / 4x4x4` 与新增的 **`FFD 圆柱 (FFDCyl)`**、**`FFD 长方体 (FFDBox)`**、**`FFD 选择 (FFD Select)`** 收纳为独立 FFD 子菜单；新增 **`一致 (Conform)`**、**`路径变形 (PathDeform)`**、**`曲面变形 (SurfDeform)`**、**`变形器 (Morpher)`** 与 **`折缝 (Crease)`** 修改器。
  - **UV 工具全面升级（整合自 Ctrl · UV）**：新增内置高速 Python 算法 **`按 UV 自动平滑 (Auto Smooth by UV)`**（按 UV 接缝自动划分 UV 岛并采用 32 色图着色分配硬边/软边平滑组，支持撤销、零外部脚本依赖）、**`按平滑组展平 UV (Flatten by Smoothing Groups)`**、**`UV 松弛 (Unwrap Relax [□])`** 及 **`RizomUV 桥接 (RizomUV Bridge)`**（自动兼容已安装插件与无插件安全提示）。
  - **样条线、骨骼与对象操作补齐（整合自 Ctrl · 样条线/创建）**：新增 **`优化样条线 (Optimize Spline)`**、样条内部 **`创建线 (Create Line)`**、**`CS 骨骼 (Biped)`**、多边形 **`插入顶点 (Insert Vertex)`**、**`冻结未选对象 (Freeze Unselected)`** 与 **`对象属性 (Object Properties...)`**。

### Changed
- 升级配置结构至 `CONFIG_SCHEMA_VERSION = 6`，既有用户更新后自动获得完整新菜单并保留全部个性化设置（主题、半径、透明度、热键与触发开关）。
- 重构 `Ctrl+Shift+右键` 为统一变换中枢（坐标系 ▸ / 操控中心 ▸ / 对齐工具 ▸ / 捕捉与切换 ▸ / 仅影响轴 / 冻结变换与姿势 ▸ / 枢轴工具 ▸ / 重置变换），操作层级更清晰、无功能堆叠。

## [0.1.5] - 2026-11-24 (Beta Update)

### Added
- **Autodesk 3ds Max 2027 Support (Python 3.13 + PySide6 6.8)**:
  - Verified full runtime compatibility on **3ds Max 2027.2** alongside **3ds Max 2026.3**.
  - Updated `PackageContents.xml` to `SeriesMin="2026" SeriesMax="2027"` and upgraded `logger.py` (`get_running_max_year()` & `rt.getDir(#maxData)`) so each Max version automatically isolates its own `userconfig/MaxHotbox` configuration and rotating logs across any UI language (`CHS`/`ENU`).
  - Updated `post_startup.ms`, `Load_MaxHotbox_Now.ms`, and `install_mzp.ms` to detect the active 3ds Max version and install/load per-version isolated bundles (`MaxHotbox_2026.bundle` / `MaxHotbox_2027.bundle`) with seamless legacy `MaxHotbox.bundle` migration.
- **Unified All-in-One Multi-Version Manager (`MaxHotbox_Manager.bat` + `packaging/manager.ps1`)**:
  - Consolidated installation, uninstallation, GitHub update checking/downloading, and multi-version plugin upgrading into a single interactive numbered `.bat` menu:
    - `[1]/[2]/[3]` Install separately for **3ds Max 2026**, **3ds Max 2027**, or **All** versions.
    - `[4]/[5]/[6]` Uninstall separately for **3ds Max 2026**, **3ds Max 2027**, or **All** versions (with per-version optional user config cleanup).
    - `[7]` Check GitHub latest release (`OMEN111111/3dsmax-hotbox`), download assets to local `downloads/<tag>/`, verify SHA-256 checksums, and extract automatically.
    - `[8]` Update already-installed Max versions selectively or all at once (online from GitHub or offline from local/downloaded packages) while preserving personal hotbox configs.

### Changed
- Replaced separate root `install.bat` and `uninstall.bat` with the single unified `MaxHotbox_Manager.bat` (CLI `packaging/install.ps1` and `packaging/uninstall.ps1` remain available as `-MaxVersion 2026|2027|All` wrappers).
- Release archive naming updated to `MaxHotbox_v0.1.5_Max2026_2027.zip` / `.mzp` / `_SHA256.txt`.

## [0.1.4] - 2026-11-24 (Beta Update)

### Fixed
- **Full 3ds Max 2026.3 Live Command Audit (~237 Commands Verified)**:
  - **Bridge & Settings (`poly_bridge` / `poly_bridge_settings`)**: Switched `Editable_Poly` direct Bridge to `cur.Bridge()` and `Edit_Poly` to `ButtonOp + Commit()`, removing `not OK` runtime crashes and single-line `case` MAXScript syntax errors.
  - **MAXScript Syntax Fixes (`poly_collapse`, `poly_extrude_settings`)**: Replaced unsafe single-line `case` calls and dangling `else if ... then` branches without `else`.
  - **Valid `Editable_Poly` & `Edit_Poly` Symbols**: Fixed `poly_weld` / `poly_target_weld` (`#Weld`), `poly_weld_settings` (`#WeldSelected`), `poly_attach` (`enterPickMode #Attach`), `poly_cut` (`#CutVertex/#CutEdge/#CutFace` & `#Cut`), `poly_outline` (`#OutlineFace`), `poly_flip` (`#FlipFace/#FlipElement` on `Edit_Poly`), and `poly_clear_sg` (`#ClearSmoothingGroups` & `#SetSmooth`).
  - **Graphite `pymxs` `BitArray` & Dead Sub-Object Safety (`graphite_tools.py`)**: Fixed 0-based `+1` off-by-one corruption in `_to_bitarray` (now 1-based `rt.execute("#{...}")`), fixed `bool`-iterator decoding in `_from_bitarray`, added `_is_dead` guards for deleted vertices/edges/faces across all Graphite selection tools, and added native `PolyToolsSelect` fallback for `Edit_Poly` modifiers.
  - **Viewport, Spline & Modifier Compatibility**: Fixed `toggle_edged_faces` using Nitrous `(NitrousGraphicsManager.GetActiveViewportSetting()).ShowEdgedFacesEnabled`, replaced non-creatable `Fillet_Chamfer` with `Spline_Chamfer` in `mod_fillet_chamfer`, and guarded `Edit_Spline` knot/segment type operations on parametric base shapes.

## [0.1.3] - 2026-11-23 (Beta Update)

### Fixed
- **Bridge Main Button & Option Box (`□`) (`BUG-001`)**: Fixed `poly_bridge` to trigger direct `ButtonOp #BridgeEdge/#BridgeBorder/#BridgePolygon` without accidentally popping the dialog, and fixed `poly_bridge_settings` (`□`) to open the numeric Bridge caddy via `PopupDialog #BridgeEdge/#BridgeBorder/#BridgePolygon` (with `#Bridge` fallback) on both `Editable_Poly` and `Edit_Poly`.
- **Deform & UV Modifiers Split (`BUG-002`)**: Separated `变形修改器` (`submenu_modifiers_deform`) from `UV 修改器` (`submenu_modifiers_uv`) so UV tools (`Unwrap UVW`, `UVW Map`, `UVW XForm`, `MapScaler`, `UVW Mapping Clear`, `UVW Mapping Add`, `Projection`) have their own dedicated submenu.
- **Spline Vertex Fillet & All `splineOps` (`BUG-003`)**: Fixed `splineOps.startFillet` (and all 20+ `splineOps.*` commands) by passing `selection[1]` for `Editable_Spline`/`Line` base objects and `cur` for `Edit_Spline` modifiers while ensuring the proper `subObjectLevel`.
- **Spline Segment Sub-Object Switching (`BUG-004`)**: Added dedicated `subobj_spline_vertex` (`1`), `subobj_spline_segment` (`2`), and `subobj_spline_spline` (`3`) commands with `max modify mode`, `numSubObjectLevels` guard, and `redrawViews()` so Spline `Vertex / Segment / Spline` all switch reliably.
- **Normalize Spline Modifier (`BUG-005`)**: Updated `mod_normalize_spline` to exit sub-object mode and instantiate 3ds Max 2021–2026's modern `Normalize_Spline2()` class first (with `Normalize_Spl()` / `Normalize_Spline()` fallback).
- **Unified Sub-Object Spatial Layout (`BUG-006`)**: Standardized muscle-memory compass positions across Vertex / Edge / Border / Polygon menus (`N = Extrude [□]`, `W = Collapse`, `NW = Cut & Planar ▸`, `SE = Graphite ▸`, `NE = Chamfer [□] / Inset [□]`).

### Added
- **Graphite Select Similar (`选择相似`) + `□` Parameter Panel (`FEAT-001`)**: Added `Select Similar` to `Ctrl+RMB` and `石墨选择工具`, supporting Object / Vertex / Edge / Polygon with a live-preview PySide6 dialog (`0%–50%` tolerance, topology & size matching, cancel-to-restore).
- **Auto Smooth & Smoothing Groups Panel (`平滑组设置框`) (`FEAT-002`)**: Added `□` panel to `自动平滑 Auto Smooth` featuring a live Auto Smooth angle threshold slider (`0°–180°`), Clear All, and an interactive `8×4` `1–32` Smoothing Groups toggle matrix.
- **Gizmo Transform Center Switching (`GIZMO 调整中心`) (`FEAT-003`)**: Added `使用轴点中心 (Pivot Point Center)`, `使用选择中心 (Selection Center)`, and `使用变换坐标中心 (Transform Coordinate Center)` to `Ctrl+Shift+RMB` and `枢轴与中心 ▸`.
- **5-Category Expanded Modifier Suite (`FEAT-004`)**: Reorganized `常用修改器` into 5 clean submenus — **常用修改器**、**变形修改器** (`Bend`, `Twist`, `Noise`, `Push`, `Relax`, `Taper`, `FFD 2/3/4`, `Spherify`, `Wave`, `Ripple`, `Stretch`, `Skew`, `Displace`)、**UV 修改器** (`Unwrap UVW`, `UVW Map`, `UVW XForm`, `MapScaler`, `UVW Clear`, `UVW Add`, `Projection`)、**样条修改器** (14 spline modifiers)、**拓扑与法线** (`Chamfer`, `OpenSubdiv`, `Weighted Normals`, `Edit Normals`, `Cap Holes`, `Lattice`, `ProOptimizer`, `Smooth`, `Slice`, `Quadify Mesh`, `Mirror`, `Turn to Poly`, `DeleteMesh`).

## [0.1.2] - 2026-11-22 (Beta Update)

### Fixed
- **Installer (`install.bat`)**: Fixed `[ERROR] install.ps1 not found.` when running `dist/install.bat` by copying `install.ps1` & `uninstall.ps1` into `dist/` and adding `..\packaging\` fallback lookup in `install.bat` / `uninstall.bat`.
- **Submenu Return Ping-Pong**: Added smart re-entry lock (`blocked_reenter_key`) when returning to a parent menu so the submenu you just exited will NOT immediately re-expand while your cursor is still resting over it; moving off to any other slot or center clears the lock immediately for seamless continuous flow.
- **Native Graphite `Dot Loop` / `Dot Ring` Parity**: Switched `Dot Loop` / `Dot Ring` and their custom live-preview parameter panel (`□`) to drive 3ds Max's official `PolyToolsSelect.DotLoop(gap, cylinderEnds, opposite)` and `PolyToolsSelect.DotRing(gap)` directly — matching native Graphite behavior 100% across Vertex / Edge / Polygon and both `Editable_Poly` & `Edit_Poly`.

### Added
- **Spline Modifiers (`样条线修改器` submenu)**: Added `Normalize Spline (规格化样条线)`, `Edit Spline`, `Extrude`, `Bevel`, `Bevel Profile`, `Sweep`, `Lathe`, `Surface`, `CrossSection`, `Fillet/Chamfer`, `Spline Relax`, `Renderable Spline`, `Garment Maker`, and `Spline Select`.
- **Complete 3-Level Spline Sub-Object Menus (`Shift + RMB` on Splines)**:
  - **Vertex Level (样条顶点)**: `Fillet (圆角)`, `Chamfer (切角)`, `Weld (焊接)`, `顶点类型 ▸` (`Corner` / `Smooth` / `Bezier` / `Bezier Corner`), `Break`, `Fuse`, `Refine`, `Insert`, `Make First`, `Connect`, `Cross Insert`, `Detach`, `Cycle`.
  - **Segment Level (样条线段)**: `Refine`, `Insert`, `Divide (拆分)` + custom `□` division count panel, `Detach (分离)`, `转为直线 (Line)`, `转为曲线 (Curve)`, `Attach`.
  - **Spline Level (样条子层级)**: `Outline (轮廓)`, `Trim (修剪)`, `Extend (延伸)`, `Detach`, `Boolean Union / Subtract / Intersect`, `Reverse`, `Close`, `Explode`, `Mirror`.
- **Graphite Step Loop (`步骤循环`)**: Added `PolyToolsSelect.StepLoop` to `石墨选择工具`.

## [0.1.1] - 2026-11-22 (Beta Update)

### Added
- **Graphite Modeling & Selection Tools (石墨工具整合与自建参数面板)**:
  - Integrated Swift Loop (快速循环), Flow Connect (流连接), Set Flow (设置流), Space Loop (间距均分), GeoPoly (几何体变圆), Quadrify All (全部四角化), Delete Iso Verts (清理孤立顶点), and Poly Constraints (无/边/面/法线约束).
  - Built native 3ds Max 2026 dark-styled PySide6 live-preview parameter panels (`□`) with zero Ribbon UI dependency:
    - **Random Select (随机选择)** — ratio slider `1%–100%`, scope toggle (all vs current selection), re-seed button, and cancel-to-restore.
    - **Select by Sides (按边数选择面)** — quick presets (Triangles `=3`, Quads `=4`, N-Gons `>4`) + custom comparison rules.
    - **Dot Loop / Dot Ring (点循环 / 点环形隔选)** — topological chain tracing with live step (`2–20`) and offset controls.
    - **Angle Select (硬边选择 / 共面选择)** — dihedral & coplanar angle threshold slider (`1°–179°`) with live preview.
- **Expanded Modifiers**: Added `OpenSubdiv`, `Weighted Normals`, `Edit Normals`, `FFD 2x2x2`, `FFD 4x4x4`, `Bend`, `Twist`, `Taper`, `Noise`, `Spherify`, `Push`, `Smooth`, `Lathe`, `Sweep`, `UVW Map`, `ProOptimizer`, organized into `常用修改器` + `变形与UV修改器` submenus.
- **Maya `Space + RMB` Hotbox**: Hold `Space + RMB` in any 3D viewport to open the Maya-style Viewpoint & Quick Hotbox marking menu (automatically suppresses `Space` keyup so 3ds Max Selection Lock never toggles accidentally).
- **One-Click Install & Uninstall Scripts**: Added root-level `install.bat` and `uninstall.bat` (supports installing directly from a Git clone without prebuilt `dist/`, plus live 3ds Max process detection and interactive config cleanup).

### Fixed
- **Maya-Style Mouse Return to Parent Submenu**: Replaced unreliable `Backspace` keyboard return with 100% mouse-driven parent return — hover the non-overlapping `‹ 返回上级` pill below the submenu hub (with dwell progress bar) OR tap `LMB` while holding `RMB` to immediately return to the parent menu.

## [0.1.0] - 2026-11-22 (First Beta Release)

### Highlights
- **3ds Max 2026 Support**: First beta release built for Autodesk 3ds Max 2026 (Win64, Python 3.11, PySide6 / Qt 6.5, `#cuiRegisterMenus`), compatible with both Chinese (`CHS`) and English (`ENU`) interfaces.
- **Multi-Level Maya-Style Radial Marking Menus (`▸`)**:
  - Context-aware `RMB` (Editable Poly / Spline / Empty Scene), `Shift+RMB` (Object / Vertex / Edge / Border / Polygon), `Ctrl+RMB` (Selection & Convert), `Alt+RMB` (Viewport & Display), and `Ctrl+Shift+RMB` (Transform & Pivot).
  - 10 hover-expandable child radial submenus (Primitives, Splines, Cameras & Lights, Modifiers, Visibility, Views, Shading, Pivot, Cut & Planar, Edge Selection) with dwell progress indicator and `Backspace` parent return.
- **Maya-Style Right-Side Option Boxes (`□`)**:
  - Modeling & creation actions (Extrude, Inset, Bevel, Chamfer, Connect, Bridge, Weld, Outline, Relax, Detach, Create Shape, Box, Sphere, Cylinder, Plane, etc.) split into main viewport-interactive drag/create mode and right-side `□` numeric caddy / instant-create mode.
- **5-Zone Full Hotbox**:
  - Configurable hold-key trigger (default `` ` ``, customizable to `Space` / `F8` / `F9` / disabled) or click-to-run mode with Center / North / South / West / East zones.
- **Native 3ds Max 2026 Styling & Smooth Performance**:
  - Flat neutral dark gray theme (`max2026_native`), refined Autodesk blue highlight, zero-overlap 8-way layout, and lightweight in-place repainting for smooth cursor tracking.
- **Dedicated Menu Bar Button & 1-Click Native Quad Menu Switch**:
  - Adds `MaxHotbox [热盒]` / `MaxHotbox [四元]` directly to the 3ds Max 2026 menu bar; clicking opens the visual Settings & Menu Editor with instant 1-click switching back to 3ds Max's native Quad Menu.
- **Standard Packaging**:
  - Autodesk `.bundle` package (`PackageContents.xml`), drag-and-drop / Run Script `.mzp` installer, release `.zip`, Windows `install.bat` / `uninstall.bat`, and live hot-reload script `Load_MaxHotbox_Now.ms`.
