the purpose of this page is to let me try out things in the Markdown-Diagram plugin "mermaid".
----
### info
```mermaid 
info
```
### resources
* https://www.freecodecamp.org/news/how-to-add-diagrams-to-github-readme/
* https://blog.starmorph.com/blog/mermaid-js-tutorial
* https://pub.towardsai.net/floundering-with-mermaid-1f6b2d7b6500

### basic L->R flowchart
```
flowchart LR
  A --> B
  B --> C
```
```mermaid
flowchart LR
  A --> B
  B --> C
```   

### basic ERD diagram
[ERD Docs](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
```
erDiagram
direction LR

subgraph AB_space 
table_a {
  int id PK
  text value UK "every value is unique"
}
table_b {
  int aId FK
  float value
}
table_a ||--o{ table_b: "table_a.id = table_b.aId"
end
subgraph CD_space
    table_c
end
table_c |o..o| AB_space: "associated"
```
```mermaid
erDiagram
direction LR

subgraph AB_space 
table_a {
  int id PK
  text value UK "every value is unique"
}
table_b {
  int aId FK
  float value
}
table_a ||--o{ table_b: "table_a.id = table_b.aId"
end
subgraph CD_space
    table_c
end
table_c |o..o| AB_space: "associated"
```