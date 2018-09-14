
Component | Convention | Rationale
-- | -- | --
Controller filenames | snake_case.js | Rails works that way
Identifiers | kebab-case | Sometimes used as part of HTML attribute names; analogous to CSS classes, which are conventionally kebab-case
Action names | camelCase | Map directly to JavaScript controller methods
Target names | camelCase | Map directly to JavaScript controller properties
Data attributes | camelCase + kebab-case | Thin wrapper around the HTMLElement.dataSet API; camelCase names in JS, kebab-case attributes in HTML

From [Kebab-cased or underscore_cased targets #70](https://github.com/stimulusjs/stimulus/issues/70#issuecomment-359991756)