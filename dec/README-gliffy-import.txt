GLIFFY IMPORT - CYBERFLOWS SERVICE ACCOUNT & SECRETS PATTERN (21 diagrams)
=========================================================================

Each file in xml/ is an uncompressed draw.io (mxGraph) XML diagram, which is the
XML format Gliffy for Confluence imports. The diagrams are built from real shapes,
connectors and text (not embedded images), so they are fully editable in Gliffy.

File name = diagram number (matching Figure N and diagram-NN.png in the Confluence
package) + the section it belongs to.

Import into Confluence (one diagram at a time)
----------------------------------------------
1. Edit the page and insert a Gliffy diagram (type /gliffy, or Insert > Gliffy Diagram).
2. On the Gliffy start screen click "Import a Diagram".
3. Browse to the .xml file (e.g. diagram-01-the-three-links-that-make-the-pattern-work.xml)
   and open it. The diagram opens in the Gliffy editor.
4. Save, name it (e.g. "Figure 1 - Three links"), and return to Confluence.
5. Delete the matching !diagram-NN.png! image from the page if you used the
   wiki-markup package, so the editable Gliffy diagram replaces it.

What to expect after import
---------------------------
- Flowcharts: every connector is attached to its shapes, so moving a box keeps the
  arrows attached. Containers (subgraphs) sit behind their contents as plain boxes.
- Sequence diagrams: participants, lifelines, messages, notes, alt/else frames and
  step numbers are separate shapes. Message arrows are drawn between fixed points
  (not attached), which is normal for sequence diagrams.
- Gliffy's draw.io importer may simplify a few shape types (e.g. the database
  cylinder or the alt/else tab may come in as a plain rectangle) and may straighten
  curved connector bends. Content, layout and colours are preserved.
