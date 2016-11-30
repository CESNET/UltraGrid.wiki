Here you can check various UltraGrid compatibility issues.

Features
--------

-   Real-Time DXT compression - graphic card capable at least of OpenGL 3.1 (currently only Linux)

Codecs
------

| Driver    | RGBA | UYVY/Vuy2/DVS8 | R10k | v210 | DVS10 |
|-----------|------|----------------|------|------|-------|
| DeckLink  | yes  | yes            | yes  | yes  | no    |
| DVS       | no   | yes            | no   | no   | yes   |
| quad      | no   | yes            | no   | yes  | no    |
| QuickTime | yes  | yes            | yes  | yes  | yes   |
||

| Driver    | RGBA | UYVY/Vuy2/DVS8 | R10k | v210      | DVS10     |
|-----------|------|----------------|------|-----------|-----------|
| DeckLink  | yes  | yes            | yes  | yes       | t.t. v210 |
| DVS       | no   | yes            | no   | no        | yes       |
| QuickTime | yes  | yes            | yes  | yes       | yes       |
| SAGE      | yes  | yes            | yes  | t.t. UYVY | t.t. UYVY |
| SDL       | yes  | yes            | yes  | t.t. UYVY | t.t. UYVY |
| OpenGL    | yes  | yes            | yes  | t.t. UYVY | t.t. UYVY |
||

Legend:

-   **t.t.** = transformed to (on receiver)
