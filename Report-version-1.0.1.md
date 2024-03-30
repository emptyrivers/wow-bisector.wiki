
As of report version 1.0.1, there are three parts to the report, in the following order:

### Report Summary

This part begins with the line `Bisector Report:`, and provides the following information:

- report version
  - the report version. Refer to this document for instructions on how to interpret a particular report version.
- step count
  - The total # of steps (UI reloads) Bisector took, relative to an estimate of the min & max # of steps Bisector could have taken. Provided mainly for debugging purposes & because it's mildly interesting.\
- hints taken
  - The # of addons which were included or excluded from the enabled set via hints.
- Unproven AddOns
  - The # of addons which remain in Bisector's queue of addons to test. This line is only shown if the report was produced before the end of the bisect session.
- Disproven Addons
  - The # of addons, not including hints, which were tested & found not to be necessary to reproduce the issue.
- Proven Addons
  - The # of addons, not including hints, which were tested & found to be necessary to reproduce the issue

### Addon Tree

This report part begins with the string `Narrowest set of addons that reproduces the issue:`, which is then followed with a dependency tree of all addons Bisector considers relevant to the bisect session. Each root node in the tree view is an addon with 0 dependencies, and the rest of the nodes are addons with at least one dependency (optional dependencies are not counted). The string @ each node of the tree view should be interpreted as follows:

`flag:Addon Title @ version`

`Addon Title` & `version` are strings from the addon's toc metadata (if `version` is not provided, it will be displayed as `unknown` in this report). The `flag` symbol should be interpreted as follows:

- I
  - currently unused
- T
  - The addon is in Bisector's queue of addons to test.
- P
  - The addon has been proven to Bisector's satisfaction as being necessary to reproduce the issue.
- H
  - The addon is excluded from Bisector's queue via a `+hint` or a `-hint`.
- D
  - The addon is a dependency of another addon. Bisector does not attempt to test the enable/disable state of dependencies directly.
- E
  - The addon is excluded from the addon test set. This either is because of a `!hint`, or because the addon was not part of the original addon set at `/bisect start`
- A
  - The addon is automatically enabled for the bisect session. This is reserved for debugging addons like !Bugsack or DevTool, and of course Bisector itself.

Furthermore, the flag will be displayed in upper case if the addon was loaded at the moment of the last `/bisect bad` command. Otherwise it will be lower case.

Addons which have more than one dependency will be displayed multiple times in the tree view (once for each dependency displayed), though for brevity any dependents of that addon will not be displayed. Supernumerary occurences of the same addon in the tree will be displayed as follows:

`...Addon Title (see above)`

For the sake of readability, Addons which are proven to not be necessary are not included in the tree view. Additionally, the tree view is sorted by flag (in the same order as the above list), and then ascending alphanumerically by Title.

### Libraries

This report part begins with the line `Libraries:`, and is only included if LibStub is installed. If LibStub is installed, then a snapshot of the currently registered libraries is displayed in this report part.Each line represents a different library registered with LibStub, and should be interpreted as follows:

`Library Major @ minor`

Where `Library Major` is the major version (what is normally considered the 'name' of the library), and `minor` the minor version.
