# Spatium

Internal desktop tool for manual manipulation of point cloud data and supporting vector data. A mix of GIS and CAD tools, replacing a MicroStation + Terrasolid + QGIS workflow. Requirements are still being gathered through interviews with current users, so treat everything below as provisional.

## Stack (initial decisions)

- **Host:** QGIS plugin (PyQGIS, C++ where needed). A standalone shell around the QGIS libraries stays an option if the plugin proves too limiting.
- **Vector backend:** PostGIS. One layer = one table, and each table holds a single geometry type (Z-aware: PointZ, LineStringZ, PolygonZ).
- **Point clouds:** kept as files, not in the database. COPC (LAZ-based, spatially indexed) is the default format; PDAL for processing. Do not use pgpointcloud.
- **2D view:** the QGIS map canvas, using the QGIS symbology engine for vector styling.
- **3D and section views:** a custom second renderer (not QGIS's built-in 3D view). This is the largest engineering task and the core of the product, not an add-on.
- **Licensing:** QGIS is GPL. The software is for internal use only; revisit if distribution is ever planned.

## Design priorities

- Emphasis is on GIS functionality. CAD-style vector editing (precision input, snapping, Z handling) plays a supporting role.
- The 3D/section views are central: profile and section views, tracing lines from the cloud, and Z values taken from points.
- Views should share selection, snapping, edit state and cursor with the map canvas.

## Window management

Goal: MicroStation-like, with one parent window and child views inside it. Views must not appear as separate entries in the OS taskbar.

Options to spike, in order of effort:
1. Floating `QDockWidget`s parented to the QGIS main window. This is how QGIS does multiple map views itself.
2. A `QMdiArea` added as a page of the main window's central `QStackedWidget` (`iface.mainWindow().centralWidget()`), switchable with the Map page.
3. Qt Advanced Docking System (LGPL) inside either of the above, for free-form tabbed and floating layouts.

Notes:
- Do not reparent the main map canvas. Use a second synced `QgsMapCanvas` as a child view.
- The custom renderer should use `QOpenGLWidget` (or `QRhiWidget` on Qt 6), not `QWindow::createWindowContainer`, which has clipping, z-order and focus problems inside MDI and docking containers.
- Check whether the target QGIS build uses Qt 5 or Qt 6.

## Concurrent editing

- Edits commit automatically, one operation at a time; there is no long-lived edit session.
- Write through the data provider or custom map tools rather than the QGIS edit buffer. The cost is that QGIS's built-in undo/redo is lost, so the plugin needs its own undo stack.
- Concurrent edits are last-write-wins unless a row version or `updated_at` check is added. This needs a deliberate decision.
- Use PostgreSQL `LISTEN/NOTIFY` (or a change table fed by triggers) so other clients refresh changed features.

## Open problems (to be decided separately)

- **Point cloud edit storage.** COPC/LAZ is compressed and chunked, so in-place edits mean rewriting chunks. Likely needs a delta or overlay layer merged periodically, plus undo and multi-user conflict handling.
- **Undo model** across the map, 3D views and the database.
- **Conflict policy** for concurrent vector edits.
- **Plugin vs. standalone shell**, to be decided after interviews and the spike.

## Interview questions

- How much time is spent in plan view versus sections and 3D?
- Which Terrasolid tools are actually used (classification routines, breakline tracing, cross-sections, trajectory or image-based work)?
- Dataset sizes (points per project, tiles) and how many people edit the same area at once?
- Do users edit points, or only vectors derived from them?
- Which MicroStation CAD behaviours are non-negotiable (precision input, snapping modes, DGN interoperability)?

## Feasibility spike (2-3 weeks)

1. Setup: pin the QGIS LTR version, dev environment, sample COPC data and PostGIS tables.
2. Window management: compare docks, MDI and ADS; decide.
3. Second renderer: COPC point rendering with level-of-detail in a `QOpenGLWidget`, a section view driven by a line on the map, linked cursor, and performance measurements against QGIS's built-in 3D view.
4. Vector round trip: a custom map tool that digitizes a LineStringZ with Z from nearby points, commits immediately through the provider, and refreshes a second client via `LISTEN/NOTIFY`.
5. Review: write up findings and decide whether to continue with the plugin approach.

Exit criteria: 3D and section views run interactively on real data, Z-aware edits round trip through PostGIS to other views and clients, and the window management is acceptable to at least one interviewed user.
