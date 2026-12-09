# ghostide-templates

The living template catalog for GhostIDE (v3.70.0+).

GhostIDE's Tools -> Templates panel fetches `catalog.json`
from this repo's raw URL when the panel opens, so new
templates published here appear in the app with no app
update. Template files live under `templates/<id>/` and
are downloaded only when a user picks that template; the
app verifies each file's downloaded size against the size
listed in `catalog.json` before writing anything.

Each catalog entry declares its files (path + size in
bytes), the `{{variables}}` it substitutes
({{project_name}} and {{date}}, plus the legacy
{{name}} / {{pkg}} / {{year}}), a main file to open after
install, and an optional starter prompt. Unknown
{{variables}} in a template are left untouched and noted
at install time.

The starter set mirrors the templates bundled with the
app, so the gallery works fully offline from the bundled
copies and gains anything added here when online.
