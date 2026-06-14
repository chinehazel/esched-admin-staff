# LGU Iligan e-Sched — HTML/CSS Separation

PHP code stripped out so you can redesign in plain HTML/CSS, then re-merge with PHP later.

## File pairs

| Original PHP                  | HTML                          | CSS                          |
|-------------------------------|-------------------------------|------------------------------|
| admin_dashboard.php           | admin_dashboard.html          | admin_dashboard.css          |
| admin_audit_logs.php          | admin_audit_logs.html         | admin_audit_logs.css         |
| admin_manage_services.php     | admin_manage_services.html    | admin_manage_services.css    |
| admin_manage_facilities.php   | admin_manage_facilities.html  | admin_manage_facilities.css  |
| admin_manage_users.php        | admin_manage_users.html       | admin_manage_users.css       |
| employee_registry.php         | employee_registry.html        | employee_registry.css        |
| facility_details.php          | facility_details.html         | facility_details.css         |
| change_password.php           | change_password.html          | change_password.css          |

`create_temp_admin.php` skipped — it has no UI worth redesigning (just `echo` output for one-time setup).

## What changed

1. **PHP stripped.** Dynamic values replaced with realistic sample data so you can see the layout filled out.
2. **Inline `style="..."` → CSS classes.** All styling now lives in the `.css` file. The HTML is much cleaner to read and edit.
3. **PHP loops → 2–3 sample rows.** Tables show one or two "active" rows plus an "inactive/disabled" row so you can see all visual states at once.
4. **Comments mark where PHP goes back.** Look for `<!-- PHP: ... -->` in the HTML.
5. **JavaScript kept intact** — it's not PHP, so no reason to touch it.
6. **`includes/header.php` not included.** Each page is standalone right now; you can drop a top nav back in once you've redesigned.

## When you're ready to re-merge PHP

The PHP comments (`<!-- PHP: ... -->`) tell you where the dynamic bits go. Generally:
- Replace sample table rows with the original `while (pg_fetch_assoc(...))` loop.
- Replace hardcoded counts with the original `pg_num_rows(...)` calls.
- Replace `<option>` lists in selects with the foreach loops.
- Restore `<?php echo htmlspecialchars($var) ?>` on user-supplied values.

## Notes

- Color palette stays the same: primary `#1e3a8a`, success `#10b981`, warning `#f59e0b`, danger `#ef4444`. Easy to swap city-wide by editing those across the CSS files (or pulling them into CSS variables).
- `change_password.css` already uses CSS variables (`--primary`, `--accent`, etc.) since the original did.
- Several patterns repeat across pages (the page-header banner, the data-table card, the modal). If you want to unify them later into a `shared.css`, those are the obvious candidates.
