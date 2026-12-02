## Overview

## Processes

## Open Items

**Active projects**

```base
filters:
  and:
    - file.folder == "10 Projects/" + file.basename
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
        - file.folder == "10 Projects/" + file.basename
views:
  - type: table
    name: Linked notes
```
