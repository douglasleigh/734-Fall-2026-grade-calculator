# OLED / EGLC 734 Final Grade Calculator — Fall 2026 (v4.41)

A self-contained HTML grade planning tool. All grade calculations and file parsing take place in the browser. This package contains no student records.

## Deploy on GitHub Pages

1. Create a repository (e.g., `734-grade-calculator`).
2. Extract this ZIP and upload `index.html`, `.nojekyll`, `README.md`, and `personal-grade-template.xlsx` to the root of your chosen publishing branch. The template is optional; the HTML page also contains an embedded copy for local download, so `index.html` alone works offline.
3. Go to Settings > Pages. Choose Deploy from a branch; select your publishing branch (e.g., `main`) and `/(root)`, then save.
4. Verify the published page, including the Excel and CSV importers, automatic date, print output, and session clearing in representative student browsers. Use only synthetic grades for deployment testing.
5. Share the published link in Digital Campus / Canvas only after any required institutional privacy or accessibility review. Do not commit actual student files, screenshots, grade reports, or credentials.

Official deployment guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

To test before hosting, download `index.html` and open it in a current desktop browser. No build, backend, or external dependency is required. Upload the same HTML to LMS Files as a downloadable alternative. Canvas/Digital Campus file previews may disable JavaScript; the static fallback notice explains this. For an interactive experience, link the hosted GitHub Pages URL as an External URL in the course module and select Load in a new tab. Do not attempt to bypass LMS script restrictions. Canvas guidance: https://community.instructure.com/en/discussion/653954/embedded-youtube-videos-in-an-uploaded-file-not-playing

## Student instructions

- Choose your course section. The date defaults to today in Pacific time; change it to arrange unscored items by original course deadline. Actual scores are never converted from projected scores by changing the date.
- Enter only earned, posted grades in Actual scores. A blank is ungraded; zero is a real score. Move ungraded or extended items to projected coursework; use the Submitted, not yet graded checkbox as needed. For an individual approved deadline on Quizzes 1–6 or Activities 1–6, expand Set individual deadline on an ungraded assessment and select the date and time (Pacific); Apply deadline. Activity 7, Final Exam, and Extra Credit have a fixed December 18, 2026, 11:59 p.m. Pacific deadline; no overrides are available and no exceptions beyond the semester end are granted. Use Restore original to undo it. No reasons are collected. The planning calendar groups blank items by date, not time; an explicit status overrides automatic grouping.
- Enter projected scores separately. These do not affect current accumulated points. Optional percentage presets at the top of Section 3 replace the regular projections shown there; edit any prefilled score individually. Invalid numeric entries are cleared and a warning remains until corrected or explicitly cleared.
- Download the blank Excel template, complete it with actual earned scores from the LMS, save it as .xlsx, then choose Upload grade file. The CSV importer remains available but is not promoted in student-facing instructions. The Assessment and Points Possible columns and all headers are protected against editing; only Score and Status cells are editable. Worksheet protection is intended to prevent accidental changes, not to provide security; the importer independently validates the entire template. Use the template Status dropdown: Graded, Submitted - not graded, Not submitted, or blank. Only numeric actual earned scores belong in the Score column. A blank score remains editable; an actual zero is locked. Numeric scores (including zero) import as locked actual grades, with both the slider and numeric field disabled. Blank scores remain unlocked. To correct imported grades, select a corrected grade file or clear the calculator and manually enter scores. Verify imported scores against the LMS; never import What-If values.
- For extra credit, enter 0–30 expected correct questions in the extra-credit calculator and apply the projection (3.5 points each). It also shows the total correct answers needed to meet the target with current regular projections, or indicates if extra credit cannot close the gap. Already graded extra credit cannot be changed by this control.
- Use Print / save PDF to produce a dated grade planning report, not an official grade report. The printout includes the full planning and academic progression disclaimer.
- Use Clear all scores now before leaving a shared device. The calculator does not retain scores across sessions. It does not erase your original grade file or a downloaded/printed report.

## Confirmed original course schedule

Source: `734 Course Summaries (due dates).docx`, student-view summaries for sections 25, 26 and 27, supplied December 1, 2026. These are original section-wide dates and do not replace individual late-submission allowances or accommodations.

| Item | 25HY | 26HY | 27HY |
|---|---|---|---|
| Quiz 1 | Sep 14 | Sep 14 | Sep 14 |
| Activity 1 | Sep 21 | Sep 21 | Sep 21 |
| Quiz 2 | Sep 28 | Sep 28 | Sep 28 |
| Activity 2 | Oct 5 | Oct 5 | Oct 5 |
| Quiz 3 | Oct 12 | Oct 12 | Oct 12 |
| Activity 3 | Oct 19 | Oct 19 | Oct 19 |
| Quiz 4 | Oct 26 | Oct 26 | Oct 26 |
| Activity 4 | Nov 2 | Nov 3 | Nov 2 |
| Quiz 5 | Nov 9 | Nov 9 | Nov 9 |
| Activity 5 | Nov 16 | Nov 16 | Nov 18 |
| Quiz 6 | Nov 23 | Nov 23 | Nov 23 |
| Activity 6 | Nov 30 | Nov 30 | Nov 30 |
| Activity 7 | Dec 18 | Dec 18 | Dec 18 |
| Final Exam | Dec 18 | Dec 18 | Dec 18 |
| Extra Credit Items | Dec 18 | Dec 18 | Dec 18 |

Quizzes 1–6 and Activities 1–6 are due at 8 a.m. Pacific. The three December 18 items are due at 11:59 p.m. Pacific. For date-only planning, items due today remain projected by default unless an actual grade was entered.

## Excel and CSV handling

Recognizes current assessment headers from all three supplied administrative CSV formats, independent of their order, and the anonymous personal template (Assessment, Score, Points Possible, Status). The .xlsx importer requires a single worksheet named Grades, exactly four named columns (order can vary), and all 15 recognized assessment rows. It rejects extra populated or explicitly stored columns/rows, other worksheets, formulas, merged cells, nonnumeric or changed Points Possible (including text-formatted numbers), invalid scores/statuses, and contradictory score/status combinations. Blank status infers graded from a numeric score or otherwise uses due-date placement. A numeric score with Graded or blank status locks the actual grade; Submitted - not graded and Not submitted require a blank score. A wholly blank additional Excel column that is not represented in the file is indistinguishable from an unused column. Dropdown restrictions in the workbook are enforced again in the importer. Older four-column personal CSVs are accepted only if they conform to the same schema and status choices; LMS exports are handled separately. Rejects a Canvas-style cohort export with more than one data row (excluding the Points Possible row). Instructor exports must never be provided to students. Student CSV availability and format remain unverified for Pepperdine. Manual entry and the anonymous template are alternatives.

Only the 15 current assessment codes, numeric values, section number when recognizable, and relevant status are retained in working memory. Student names, IDs, administrative notes, legacy assignments and exercises, and LMS aggregate columns are not copied into application state. Excel and CSV files are read locally, not uploaded. Only allowlisted assessment values enter calculator state. No author metadata or names/IDs are retained; the original file is not edited or erased. The XLSX reader uses native browser ZIP decompression (DecompressionStream with deflate-raw), limited to small standard Open XML files, with bounded decompression. Older browsers may require manual entry. No external parser scripts or network calls are used. Blank scores remain ungraded. An unexpected EX / excused value in a current assessment stops the import rather than changing the grading denominator. EX entries in ignored legacy columns do not matter. An accepted replacement import clears existing grades, projections and individual deadlines after confirmation when entries exist.

## Grade rules

1,000 regular points: 6 quizzes x 25 = 150; 6 activities x 50 = 300; Activity 7 = 200; Final Exam = 350. Up to 105 extra credit points. Final raw-point thresholds: A >= 900; B >= 800; C >= 700; D >= 600; F < 600. No rounding of final grade thresholds; exact entered values are stored as integer millionths of a point. Entry supports up to six decimal places. Required planning averages are rounded upward to two decimals. The current grade is an interim raw-point measure using actual points divided by graded regular points, plus actual extra credit in the numerator. Blank projections contribute zero only to the displayed hypothetical scenario, not to actual scores. Graduate academic progression requirements are separate from the course grading scale.

## Privacy and limitations

- No grade data is written to localStorage, sessionStorage, IndexedDB, cookies, URL parameters, or a remote server. No analytics, third-party scripts, or network APIs are used. The HTML contains a Content Security Policy that disallows outgoing network connections and form submissions.
- The only browser-storage operation is deletion of this application's specific legacy v2 storage key, if present on the same origin. No old grades are read or restored. If a previous version was used on a different origin, remove that version's site data there.
- Session clearing occurs through fresh initialization, pagehide (navigation / closing / reloading), and persisted pageshow (back/forward-cache restoration). These are safeguards, not a promise of forensic erasure. Browser crashes, tab snapshots, OS memory, managed devices, extensions, downloads, and print history are beyond the page's control. Clear scores explicitly on a shared device before stepping away.
- The static host may retain routine page-access logs (such as IP addresses). No grade records are sent to the host by the application. Avoid hosting a legacy version or introducing tracking, remote scripts, or server-based import tools.
- The browser print/save dialog creates a local or user-selected copy that may contain sensitive scores even without explicit identifiers. The page cannot remove these copies.
- This is a planning tool, not an authenticated gradebook. It cannot verify the identity, completeness, or official status of a grade file, and a user can change their input data. It cannot guarantee a final grade or academic standing.

## Validation and future maintenance

Validated in Chromium using synthetic data built from the three real export header structures: locks, zero vs blank, date placement, ungraded submissions, no-rounding boundaries, rejection of unexpected EX and multiple students, explicit reset, simulated page lifecycle clearing, no observed outgoing network requests, mobile width, and print PDF layout. The testing environment rendered the HTML directly; an actual hosted deployment, cross-browser lifecycle behavior, and actual student exports still need verification.

Version 4 additional checks: Chromium rendering with JavaScript, Excel template import, lock of numeric and zero scores, strict rejection of extra columns, wrong or text-formatted maxima, invalid status and status/score conflict, custom date/time and focus restoration, extra credit calculation, print content, mobile reflow, keyboard skip navigation, keyboard status toggling, labels for every rendered input, CSV synthetic-identifier exclusion across all three export formats, and no observed network requests. These are targeted checks, not a formal accessibility certification. Screen-reader testing in NVDA/JAWS/VoiceOver, browser-specific date and time controls, zoom, local file downloads, real student exports, and a live GitHub Pages deployment still require validation. A test environment policy prevented file:// navigation; the HTML was loaded directly into Chromium for testing. The self-contained file is intended for local opening as in the previous version.

For future terms, update the BASE assessment data and section-specific dates in items(), including due-time display if the schedule changes. Review the maximum regular and extra credit points, thresholds, and report text together. Test import header matching after LMS changes and use synthetic regression fixtures. Keep all student information outside the repository.

## Version 4.2 changes and verification

- The fixed final deadlines are enforced in the interface and deadline resolver for Activity 7, Final Exam and Extra Credit, based on the instructor-supplied policy. No override is available on these rows. Earlier assessments retain individual planning deadlines.
- Direct numeric score entries outside 0–maximum, nonnumeric inputs recognized by the browser, and values with more than six decimal places are cleared rather than clamped or restored to a previous score. The grade calculation excludes the cleared entry. Valid fractional scores remain permitted. Inline warnings persist after leaving the field.
- The extra-credit question count must be an integer from 0 to 30. Invalid counts clear and cannot be applied. Any previously applied valid extra-credit projection is unchanged until a new valid count is applied or the projection itself is cleared.
- Sections 4 and 5 report a target above the maximum attainable total as unattainable, and an exact target below an already-secured letter grade as exceeded. Reaching a higher grade still satisfies a lower minimum target. Feasibility assumes remaining ungraded points are available.
- The protected workbook retains the Status dropdowns and adds Stop-style numeric validation in B2:B16: a blank or a number between zero and the corresponding Points Possible, with up to six decimal places. Excel may offer Retry/Cancel rather than automatically clearing a cell, and pasted entries can bypass validation. No macros are used. Invalid imports are rejected atomically; the original workbook is never modified by the calculator.
- Chromium regression checks passed for invalid score clearing, persistent warnings, valid fractional grades, invalid and valid extra-credit counts, fixed deadlines, target bounds in both sections, optional presets and individual edits, protected workbook import, and print disclaimer content. The workbook's validation, protection, and embedded-file identity were verified structurally. Actual Microsoft Excel editing and cross-browser hosted testing remain to be done. Print pagination was not revalidated.

## Version 4.3 forecast and print improvements

No projections means no forecast (unless all grades are actual). Partial projections explicitly assume unspecified scores are zero for the scenario only. Both screen and report show target feasibility, regular and extra-credit subtotals, and maxima with and without further extra credit. Required averages use the stated denominators and round upward only for display. Fractional scores, including exam and extra credit, remain supported; the question calculator is an optional full-credit-equivalent estimate.

## Version 4.4 interface wording

- Target dropdown labels: A · 900+ points; B · 800 to < 900 points (default); C · 700 to < 800 points; D · 600 to < 700 points. Exact point thresholds and autocomplete settings are unchanged.
- Student-facing import instructions emphasize the protected Excel template. Download precedes Upload; the initial and reset messages say “Use only your own gradebook records.” The CSV importer, cohort-export rejection, EX rejection, score locks, and privacy controls remain unchanged.
- The submitted checkbox and report status read “Submitted, not yet graded”; the existing Excel template and its Status dropdown values are unchanged for compatibility. The actual-to-projection action reads “Move ⬇ to projected”.
- The automatic placement button identifies the original section deadline (“Use YYYY-MM-DD”). If an individual deadline override exists, using this button explicitly confirms removal of that override before restoring the original date. Existing actual-score removal confirmation is preserved.
- The final semester deadline notice now includes Office of Student Accessibility and GSEP Registrar policy, as well as the course syllabus.
