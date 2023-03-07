:warning: _Onderhanden werk_ :warning:

# GitHub branches model
Onderstaand diagram toont het principe hoe we de branches beheren om tot een nieuwe publicatie te komen.

```mermaid
gitGraph
  commit
  commit id: "Start" tag: "v1.0.0" type: HIGHLIGHT
  branch hotfixes
  checkout main
  branch ontwikkeling
  commit id: "Start ontwikkeling" type: REVERSE
  branch ontwikkelaar-a
  branch ontwikkelaar-b
  checkout ontwikkelaar-a
  commit id:"A-1"
  commit id:"A-2"
  checkout ontwikkelaar-b
  commit id:"B-1"
  checkout ontwikkelaar-a
  commit id:"A-3"
  checkout ontwikkeling
  merge ontwikkelaar-a id: "feature A"
  checkout main
  checkout hotfixes
  commit id: "hotfix v1.0.1"
  checkout main
  merge hotfixes tag: "v1.0.1"
  checkout ontwikkeling
  merge hotfixes
  checkout ontwikkelaar-a
  merge ontwikkeling
  commit id:"C-1"
  checkout ontwikkelaar-b
  commit id:"B-2"
  commit id:"B-3"
  checkout ontwikkelaar-a
  commit id:"C-2"
  checkout ontwikkeling
  merge ontwikkelaar-a id: "feature C"
  checkout ontwikkelaar-b
  commit id: "B-4"
  checkout ontwikkeling
  merge ontwikkelaar-b id: "feature B"
  checkout main
  merge ontwikkeling tag: "v1.1.0" type: HIGHLIGHT
  checkout ontwikkelaar-a
  commit id: "D-1"
```