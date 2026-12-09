# Table Assigner

**Open it: https://carlybenish.github.io/table-assigner/**

Seats the students in a Canvas gradebook export at tables and in groups, room by room, and makes a
handout for each section (like "301 Group 1.pdf") plus a seating file.

Everything happens in your browser. The files you choose are never uploaded anywhere; this page has no
server. It loads two code libraries from cdnjs (jsPDF for the handouts, JSZip for the .zip), so it needs
an internet connection to make PDFs.

## What it does

1. **Students.** Choose a Canvas gradebook export (Canvas → Grades → Export → Export entire gradebook), or a
   roster file with the same first columns (no grades, so no flags). Optionally choose the current seating:
   the seating file this page made last time, or a discussion grades app Roster tab downloaded as .csv.
   Students who switched sections are matched by Canvas ID.
2. **Rooms and groups.** Describe each room as table ranges with seats ("Tables 1–20, 6 seats each"),
   which tables hold one group only, and (optionally) which tables are the front, middle and back. Give each
   section a room, a group size and, if you like, table blocks (one per TA or UA) that should hold about
   the same number of students; the fuller blocks rotate from one seating to the next. A table with two or
   more groups labels them A, B, C. When the groups don't all fit and leftovers make groups bigger, it makes just
   enough more groups one bigger (3s and 4s, never 5s) so everyone fits. Save the settings to a file to share them or
   move them to another computer.
3. **Rules for a new seating.** Each is a setting you can turn off:
   - nobody shares a group with anyone they've been in a group with before (any earlier set);
   - no two similar first names at one table;
   - nobody sits in the same part of the room (front, middle, back) in every set;
   - keep-apart pairs never share a group or a table;
   - flagged students are spread out: chronic absentees (DA zeros), students behind on homework, and
     low exam scores, one per group where it can, evenly over the table blocks, with the cutoffs you set;
   - students who never come sit as an extra member of a full group.
4. **Seat them.** Make a new seating, or add new students to the current seating without moving anyone.
   Click two students to swap them. A checklist and balance view for each section show every rule's
   result. They are on the page only; the handouts and the seating file never show flags.
5. **Handouts and seating file.** One PDF per section, with file names and headings you choose, and a
   seating file (.csv) with the discussion grades app's Roster tab columns, plus keep-apart pairs, the set's
   name and each student's earlier groups (so the next seating knows who has already worked together).

Settings (rooms, group sizes, rules, naming patterns) are remembered in your browser. Student names and
grades are not; keep-apart pairs and earlier groups are saved in the seating file.

## Updating

The page is the single file `index.html`. Replace it, commit, and push; GitHub Pages republishes it
within a minute or two.
