DB import starts with a directory of books.

Open a book. Look for two types of tags: category and features. category tags should be at the top nav level. Maybe even in the book metadata.

A category applies to that whole book. The same category can be used for more than one book.

A feature is applied at the nav level (list header) and contains all the child list elements. There is no nesting of features. The lists are flat under each feature. More than one book in the same category can contribute to a feature set. In this case, the same label for the feature should be used in each instance.

The import script opens each book and builds the following:

* a structure of categories, features, and tests. Each item refers back to the source EPUB.
* a list of source EPUBs, including their descriptions
* tests are flagged as new or changed, using the existing rules
* existing evaluations are migrated test by test

The relationship between evaluations, testsuites, and reading systems:

Reading system: name, version, etc; 
Evaluation: references a single testsuite and a single reading system

Some testsuites can have multiple evaluations per reading system (e.g. accessibility). Others are restricted to one.

Permissions

User types: admin, member, anonymous (not logged in)

Actions
Make evaluation public

Rules
Reading system visibility: all logged-in members can view all reading systems and can add an evaluation if one does not exist
Published reading system: has at least one public evaluation
Private evaluation: visible only to admin and owner
Member-only evaluation: visible to logged-in members
