# Table Assigner

**Open it: https://carlybenish.github.io/table-assigner/**

Seats the students in a Canvas gradebook export at tables and in groups, room by room, and makes a
handout for each section (like "301 Group 1.pdf") plus a seating file.

Everything happens in your browser. The files you choose are never uploaded anywhere; this page has no
server. It loads two code libraries from cdnjs (jsPDF for the handouts, JSZip for the .zip), so it needs
an internet connection to make PDFs.

## What it does

1. **Students.** Choose a Canvas gradebook export (Canvas → Grades → Export → Export entire gradebook).
   Optionally choose the current seating: the seating file this page made last time, or a discussion
   grades app Roster tab downloaded as .csv.
2. **Rooms and groups.** Describe each room as table ranges with seats ("Tables 1–20, 6 seats each").
   Give each section a room and a group size. A table holds as many groups as fit; a table with two or
   more groups labels them A, B, C.
3. **Rules for a new seating.** Nobody shares a group with someone from their current group; students
   who must be kept apart never share a group or table; frequent absentees (a number of zeros in the
   assignment columns you tick) are spread one per group.
4. **Seat them.** Make a new seating, or add new students to the current seating without moving anyone.
   Click two students to swap them.
5. **Handouts and seating file.** One PDF per section, with file names and headings you choose, and a
   seating file (.csv) with the discussion grades app's Roster tab columns.

Settings (rooms, group sizes, naming patterns) are remembered in your browser. Student names are not;
keep-apart pairs are saved in the seating file.

## Updating

The page is the single file `index.html`. Replace it, commit, and push; GitHub Pages republishes it
within a minute or two.
