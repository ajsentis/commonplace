One sentence on what this topic covers. To add a note here, put `Related: [[_<Topic> MOC]]` in it; it shows up under **Not yet grouped** until it is filed in a group below.

## Groups

### Group
Why these notes belong together.
- [[Note]]

## Not yet grouped

```base
filters:
  and:
    - file.hasLink(this.file)
views:
  - type: table
    name: Not yet grouped
    filters:
      not:
        - this.file.hasLink(file)
  - type: table
    name: Everything linked here
    order:
      - file.name
      - file.ctime
```
