# Book Inventory

## Requirements

- You should have an **h1** element with the text **Book Inventory**.
- You should have a **table** element with columns named:
  - Title
  - Author
  - Category
  - Status
  - Rate
- Your table should have at least **four rows**:
  - The first row for column headings
  - The remaining rows filled with book information

## Row Classification

- Each table row inside the table body should have one of the following classes:
  - `read`
  - `to-read`
  - `in-progress`

## Status Column Structure

- `td` elements of the **Status** column should contain:
  - a `span` element with class `status`
  - The text inside should be one of:
    - Read
    - To Read
    - In Progress
  - The value depends on the row class

## Rate Column Structure

- `td` elements of the **Rate** column should contain:
  - a `span` element with class `rate`
  - Inside it, **three empty `span` elements**

- `.rate` elements inside `.read` rows should also have an additional class:
  - `rate one`
  - `rate two`
  - `rate three`
  - This value represents the personal rating

## Styling Requirements (CSS)

### Row Background Styling

- Create **three attribute selectors** targeting:
  - `.read`
  - `.to-read`
  - `.in-progress`
- Set each of their `background-image` properties to a **linear-gradient of your choice**

---

### Span Display

- Set all `span` elements to:
  - `display: inline-block`

---

### Status Styling (Attribute Selectors)

- Use attribute selectors to target:
  - `.status` spans inside `.to-read` rows
  - `.status` spans inside `.read` rows
  - `.status` spans inside `.in-progress` rows

- For each, set:
  - `border`
  - `background-image`

---

### Status + Rate Base Styling

- Use an attribute selector to target:
  - `.status` spans
  - `span` elements whose class starts with `rate`

- Set:
  - `height`
  - `width`
  - `padding`

---

### Rate Structure Styling

- Target **direct children** of `.rate` spans using attribute selectors
- Set:
  - `border`
  - `border-radius`
  - `margin`
  - `height`
  - `width`
  - `background-color`

---

### Rating Levels Styling

- Target spans inside rating classes:

#### One Star

- Target first descendant of elements with class containing `one`
- Set `background-image` using linear-gradient

#### Two Stars

- Target first two descendants of elements with class containing `two`
- Set `background-image` using linear-gradient

#### Three Stars

- Target all three span descendants of elements with class containing `three`
- Set `background-image` using linear-gradient
