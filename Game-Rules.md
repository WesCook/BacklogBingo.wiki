### Game Rules

Game rules allow you to customize the behaviour of the bingo card generator and interface.  A description of each rule and their available values is below.

### Win Condition

The required pattern for completing a bingo.  Win states will be automatically detected based on these rules.

- Row, column, or diagonal
- Row or column
- Blackout (every tile)

### Grid Size

The size of bingo grid to generate.  If you're interacting from a mobile phone, a smaller grid may be preferred.

- Small (3x3)
- Medium (5x5)
- Large (7x7)

### Star Tile

The center tile in bingo is often marked as a freebie.  This game rule lets you customize its behaviour.

- Free Space: A star tile that automatically counts as completed and does not allow entry
- Wildcard: No category will generate here, but an entry is still required to mark it as completed.  You get to choose the category to satisfy the requirement.
- Disabled: Just a regular tile with no special behaviour

### Allow Duplicates

- Toggle checkbox

Allow the same entry to be used in multiple categories.  This enables playing by golf rules, where you try to optimize by selecting entries that count for many categories.  When this setting is disabled, duplicate entries will prevent wins until they are resolved.

### Allow Similar

- Toggle checkbox

The generator will try to prevent similar categories from being chosen together unless this is enabled.  [Groups](/WesCook/BacklogBingo/wiki/Groups) are used for determining which entries are similar.

---

### Game Modes

Game Modes are predefined sets of game rules.  Selecting one will update your existing rules with the chosen set.  Once a bingo card is generated, certain rules are locked and can no longer be changed.

#### Standard

The Standard game mode sets the following rules:

    Win Condition: Row, column, diagonal
    Grid Size: Medium
    Allow Duplicates: No
    Allow Similar: No
    Star: wildcard

#### Golf

The Golf game mode sets the following rules:

    Win Condition: Blackout
    Grid Size: Medium
    Allow Duplicates: Yes
    Allow Similar: No
    Star: Free Space

### Custom

The custom game mode does not directly set any rules.  Instead it allows you to individually customize your preferences.

Game modes are detected, not saved explicitly.  If your chosen rules match the settings above you will considered to be playing that game mode.  This means that your rules will not be overwritten if the defaults are changed in the future, you'll just be migrated to Custom.

There is an exception for [Grid Size](#grid-size) in cases where the number of categories loaded are not enough to fill a medium-sized card.  In this case, a small card can still match an existing game mode.
