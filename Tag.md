Tags are small data objects that represent an attribute of something. A person, place, thing, concept, you name it! Tags in TagStudio allow for more sophisticated [entry](https://github.com/TagStudioDev/TagStudio/wiki/Entry) organization and searching thanks to their ability to contain alternate names and spellings via aliases, relational organization thanks to parent tags, and more! Tags can be as simple or as powerful as you want to make them, and TagStudio aims to provide as much power to you as possible.

# Tag Object Structure (v9.x.x):
- `id`:
  - ID for the tag.
    - Int, Unique, Required
    - Used for internal processing
- `name`:
  - The normal name of the tag, with no shortening or specification.
    - String, Required
    - Doesn't have to be unique
    - Used for display, searching, and storing
- `shorthand`:
  - The shorthand name for the tag. Works like an alias but is used for specific display purposes.
    - String, Optional
    - Doesn't have to be unique
    - Used for display and searching
- `aliases`:
  - Alternate names for the tag.
    - List of Strings, Optional
    - Recommended to be unique to this tag
    - Used for searching
- `subtags`:
  - Other Tags that make up properties of this tag. Also called "parent tags".
    - List of Strings, Optional
    - Used for display (first subtag only) and searching.
- `color`:
  - A color name string for customizing the tag's display color
    - String, Optional
    - Used for display

## Tag Examples:

#### League of Legends

- `name`: "League of Legends"
- `shorthand`: "LoL"
- `aliases`: ["League"]
- `subtags`: ["Game", "Fantasy"]

#### Arcane

- `name`: "Arcane"
- `shorthand`: ""
- `aliases`: []
- `subtags`: ["League of Legends", "Cartoon"]

#### Jinx (LoL)

- `name`: "Jinx Piltover"
- `shorthand`: "Jinx"
- `aliases`: ["Jinxy", "Jinxy Poo"]
- `subtags`: ["League of Legends", "Arcane", "Character"]

#### Zander (Arcane)

- `name`: "Zander Zanderson"
- `shorthand`: "Zander"
- `aliases`: []
- `subtags`: ["Arcane", "Character"]

#### Mr. Legend (LoL)

- `name`: "Mr. Legend"
- `shorthand`: ""
- `aliases`: []
- `subtags`: ["League of Legends", "Character"]

### Query "League of Legends" returns results for:

- League of Legends [because of "League of Legend"'s name]
- Arcane [because of "Arcane"'s subtag]
- Jinx (LoL) [because of "Jinx Piltover"'s subtag]
- Mr. Legend (LoL) [because of "Mr. Legned (LoL)'s subtag"]
- Zander (Arcane) [because of "Zander Zanderson"'s subtag ("Arcane")'s subtag]

### Query "LoL" returns results for:

- League of Legends [because of "League of Legend"'s shorthand]
- LoL [because of "League of Legend"'s shorthand]
- Arcane [because of "Arcane"'s subtag]
- Jinx (LoL) [because of "Jinx Piltover"'s subtag]
- Mr. Legend (LoL) [because of "Mr. Legned (LoL)'s subtag"]
- Zander (Arcane) [because of "Zander Zanderson"'s subtag ("Arcane")'s subtag]

### Query "Arcane" returns results for:

- Arcane [because of "Arcane"'s name]
- Jinx (LoL) [because of "Jinx Piltover"'s subtag "Arcane"]
- Zander (Arcane) [because of "Zander Zanderson"'s subtag]

# Planned Changes
