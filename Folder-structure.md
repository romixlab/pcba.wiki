# Simplified folder structure
* b001_short_description/
    * source/ - CAD files, one folder per revision
        * b001a/
        * b001b/
    * change/ - Changelists in Markdown format, schematic, layout, test points and BOM diffs.
        * change_b001a.md - initial, mention previous projects and changes from them, if any
        * change_b001b.md - from rev.A to rev.B

(only revision A is created, B shown for clarity on how to continue using this folder structure)

# Full folder structure
- b001_short_description/ (provide description to quickly find things, only here to change it easily if need be)
    - arch/ - block diagrams, specifications, requirements
    - test/ - test plans
        - List of names and test points connected to them
            - Run better-erc when available to get net voltages and other info
        - Test scripts, ideally referencing version controlled test procedures only providing local values to them
    - source/ - CAD files, one folder per revision
        - b001a/
        - b001b/
        - lib/ - project specific library parts
            - Setup a script to generate QR code with URL to board docs
    - change/ - Changelists in Markdown format, schematic, layout, test points and BOM diffs.
        - change_b001a.md - initial, mention previous projects and changes from them
        - change_b001b.md - from rev.A to rev.B
        - Setup a command to generate differences in schematic, layout, test points locations and BOM.
    - docs/ - Datasheets for used parts, reference manuals. Ideally should be links to main datasheet storage (to not blow up repo size). Also KiCad parts contain datasheet links, what to do with those? Ideally point to the same storage so that link don’t get broken or replaced with different versions.
        - Setup a command to compare pdf’s, by sha and then page by page to find hard to spot differences.
        - Markdown file with links?
    - errata/ - Known board issues and workarounds. Rework guides. Optionally per-board-serial changes made.
        - errata_b001a.md - known issues for rev.A and possible workarounds. Mention PCBA serials that are modified
        - mod_b001a_sn010203.md - specific modifications made to the PCBA with specified SN or SN range.
    - fab/ - Fabrication data
        - gerbers/ - zip of Gerbers. Actual files to be ignored to save repo space and make sure files are sent as one unit.
            - gerbers_b001a.zip
            - gerbers_b001b.zip
            - Script to generate assembly notes from PCB file (stackup, thickness, stencil thickness, color, finish, etc)
                - As a gerber layer as well?
                - https://kibot.readthedocs.io/en/master/configuration/outputs/ReportOptions.html
        - bom/ - CSV and/or XLS BOMs, add date and variant if used to each file, as BOMs could change for the same revision as part availability change.
        - drawings/ - Assembly drawings, via charts if needed, test points DXF, contour DXF
        - assembly/ - Pick and Place files
        - netlist/ - Netlists in one or several formats?
    - pdf/
        - Schematics - sch_b001a_variant_01jan2025.pdf
        - Layout prints (one pdf, each layer on separate page)
    - release/ - Everything as one 7z archive for each revision?
        - Script to create such an archive from the project folder, filtering out only one revision?
    - graphics/ - PCB renders from top, bottom, isometry and maybe all sides as well. PNG in highest compression?
        - top_b001a.png
        - 2D PCB as SVG to be used in documentation and website
            - https://github.com/yaqwsx/PcbDraw
            - Setup a script that adds net labels to each connector pin on SVG
        - Schematics as SVG for documentation
    - mech/ - STEP (in zip), and other mechanics related files
        - Blender export if setup
        - Top and bottom silk as images?
        - Test points DXF, countour DXF here (with dimensions and holes diameters)
            - Setup a script to automatically add dimensions
        - IDF if used
        - STEP height map - simplified board with extruded bounding boxes,
            - Script to generate with nominal or max heights
        - SVG height map?
    - report/ - DRC and ERC reports, script to raise an error on gerber export if there are errors
        - Test points coordinates in CSV
        - IBOM here?
        - Bring up report
            - Generate template from CLI command
            - Generate automatic test script for an automated bed of nails setup if available
        - Other better-erc reports here