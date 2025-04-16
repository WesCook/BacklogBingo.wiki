Category lists are JSON files that include categories and metadata to build bingo cards.  Examples of valid files [can be found here](/WesCook/BacklogBingo/tree/main/public/event-lists).

The precise schema is [defined in code](https://github.com/WesCook/BacklogBingo/blob/main/src/utils/json-parse.js#L6), though described below for an explanation of each key.

All keys are required unless listed as optional.  Version 1 of the JSON format supports the following keys:

- **version**: An integer value marking the version of the JSON format being loaded.  Note: This is not the version of the category list itself.
- **name**: A string representing the name of the list as shown during previews.
- **description**: (Optional) A string offering a brief description of the list as shown during selection.  HTML is not supported.
- **gamerules**: (Optional) An object that provides default values for game rules when loading from a category list.  These values are not restricted, and must be valid for the specified game rule.  The schema includes expected types and enum values.
- **categories**: An array of category objects, containing:
  - **name**: A string of the category name to be shown on bingo cards.  Supports special tags for use as [dynamic categories](/WesCook/BacklogBingo/wiki/Dynamic-Categories).
  - **group**: (Optional) A string of the [group name](/WesCook/BacklogBingo/wiki/Groups).  Used to discourage similar categories from generating together.
