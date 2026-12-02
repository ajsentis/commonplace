## Overview

## Processes

## Open Items

**Active projects**

```base
filters:
  and:
    - file.inFolder("10 Projects")
    - file.hasLink(this.file)
views:
  - type: table
    name: Active projects
```

## Notes

```base
filters:
  and:
    - file.hasLink(this.file)
    - not:
        - file.inFolder("10 Projects")
views:
  - type: table
    name: Linked notes
```
