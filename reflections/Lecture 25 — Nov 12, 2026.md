# Lecture 25 — Nov 12, 2026

## TODO / Topics covered (revision checklist)

- [ ] Know that this was the first session after the Diwali break: no lecture, class participation grading, then project work
- [ ] Know how class participation is graded: individually, based on how actively each student takes part and how often they answer
- [ ] Know where it sits in the course grade: "Active Engagement within Learning Sessions", 20%, individual, backed by the TA's teaching diary
- [ ] Understand the difference between group marks (project, shared) and individual marks (participation)
- [ ] Know the project skeleton: one shared 16 × 16 test image saved as PNG, JPEG, and GIF, then inspected byte by byte in Java
- [ ] Know the inspector rule: every byte belongs to exactly one labelled segment (no gaps, no overlaps)
- [ ] Be able to apply the Lecture 23 pixel-index formula to the test image
- [ ] Know why the test image has a copy without alpha (ImageIO's JPEG and GIF writers want no alpha channel)

## Questions discussed in class

- How actively has each student taken part in class, and how often have they answered?
- Where is each group with its project after the break?

## Key takeaways

- First session after Diwali. The first part was class participation grading, one student at a time; the second part was project work.
- Participation is graded on what each person does in the classroom across all sessions, with nothing to submit. Lecture 10 had already said participation, attention, reading, and take-home activities carry equal weight and that strong assignments don't make up for being disengaged. This session showed it is actually graded and recorded.
- The course outline lists **Active Engagement within Learning Sessions** at 20%, evaluated individually, with the TA's teaching diary recording observations per session. That is how a grade can cover something that happens over many days.
- Project marks are shared by the group; participation is each person's own. Answering when asked in the Lecture 16–18 Q&As, and knowing the work well enough to answer, both count.
- Challenging part: participation is observed every session, so it can't be fixed at the last minute, and on project days with no lecture the chances to take part look different.
- **Project skeleton** (pushed to the group repo on Nov 9; first per-format code on Nov 13):
  - One 16 × 16 test image: red grows left → right, green grows top → bottom, blue fixed at 128. Saving the same image in all three formats keeps the comparison fair.
  - One inspector per format. A **segment** stores its start offset, length, name, and meaning; every byte of the file belongs to exactly one segment.
  - A hex dump tool prints the segments as a table, real bytes next to their meaning.
- **Lecture 23 link:** raw RGB = 16 × 16 × 3 = 768 bytes; RGBA = 1,024 bytes. Pixel at column 5, row 3 starts at (3 × 16 + 5) × 3 = 159, bytes `55 33 80` = red 85, green 51, blue 128.
- The image is built as `TYPE_INT_ARGB`, with a second copy without alpha for ImageIO's JPEG and GIF writers (the RGB vs RGBA difference). Byte order matters too: PNG is big-endian, GIF is little-endian.
- Real-world parallel: teams ship together, but each person is still seen in meetings, standups, and code reviews. Git history records the author and time of every commit, so our own repository shows who added what.
- Sources consulted: Harvard Bok Center "Assessing Class Participation", Columbia Business School "Beyond Attendance", Oracle Java Tutorials "Data Streams".
