ScholarLY is one of LilyPond's suggested projects for the 
[Google Summer of Code](https://developers.google.com/open-source/gsoc/) 2016. This document 
outlines the current state of the library and the necessary and optional parts of such a GSoC application.

Although already very useful, ScholarLY is currently quite limited compared to its potential functionality. 
This is what the GSoC project should tackle. There is a pretty clear vision as to where development should
go, and there is a distinct list of feature requests (although this could presumably be extended endlessly ...). 
However, this is *not* an all-or-nothing development: more or less any step that is achieved will be 
available afterwards and may have simplified the next step.

### Current Functionality

The main component of ScholarLY that is already in place is the `annotate` module loaded with

```lilypond
\include "openlilylib"
\useLibrary ScholarLY
\useModule ScholarLY.annotate
```

This allows the inclusion of different kinds of annotations within a LilyPond input file