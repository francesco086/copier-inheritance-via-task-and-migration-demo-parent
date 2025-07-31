# Copier template inheritance via task and migrations demo: Parent Template

## v2.0.0

Questions: same as v1.0.0, plus favorite color.

### Files

- `info.md`
  ```
  # Info

    The favorite animal of the user with name {{name}} is {{favorite_animal}}.
    The favorite color of the user with name {{name}} is {{favorite_color}}.
  ```
- `user.md`: same as v1.0.0

## v1.0.0

Questions: name and favorite animal.

### Files

- `info.md`
  ```
  # Info

  The favorite animal of the user {{name}} is: {{favorite_animal}}.
  ```
- `user.md`
  ```
  # {{name}}

  This is the file of the user {{user}}.
  ```
