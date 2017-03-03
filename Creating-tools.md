# Building Tools

Throughout the IFS project, we will be integrating several tools for assessment and visualization of student work and model data. There are three streams of assessment and feedback tools, visualization, software development and writing tools.

# Before you start

Currently, any tool integrated into the IFS must be called via the command line. This doesn't limit the IFS to only command line tools but indicates that any tool that requires web access must handle this connection themselves.

ALL tools should write to stdout/stderr ( for the time being) should return a JSON formatted response and report any crashes via thrown errors.

# Creating your own tools

The current IFS system requires that tools set for integration are **command-line-tools **in which** output is formatted in json stdout/sterr**.

All tools must provide feedback in a json object of the form:
```javascript
{
  "feedback": [ multiple feedback objects allowed described below ]
}
```

## Mandatory Tags for all
 * toolName ( The name of the tool providing feedback )
 * type ( The type of feedback being provided, ex. Spelling)
 * filename ( The filename the feedback applies to )

## Writing Tools

The feedback of all writing tools is currently displayed the feedback page, which is a text area with highlighted and marked-up text. If you wish your tool to highlight, tag, mark-up additional text you must include the following output in tags in your json

### Writing Mandatory Tags
 * lineNum ( The line number in the document )
 * wordNum ( The word number on the specific line )
 * target  ( word or set of words to search for )
 * suggestions ( an array of possible suggestions for the feedback item )

### Writing Optional Tags
 * charPos  ( The global character position from the start of the file.)
 * linePos  ( The relative character position from the start of the line. )
 * feedback ( Description of the feedback issues )
 
## Programming Tools ( Under Construction )
## Visual Tools ( In Progress )

Visual tools can contain their own individual tags relative to the display, so long as the type-tag is specified as visual.
