As of version 1.0.0, metaJSON use a template engine [mustache](http://mustache.github.io/mustache.5.html) to generate code. This means changes of generated code are easier and do not require some Python knowledge.

Here's the template files for the iOS code:
```
├── APIParser
│   ├── _PREFIX_APIParser.h
│   └── _PREFIX_APIParser.m
├── AbstractInterfaceFiles
│   ├── __CLASSNAME_.h.mustache
│   ├── __CLASSNAME_.m.mustache
│   ├── array_property.mustache
│   ├── multiple_property.mustache
│   ├── multiple_property_implementation.mustache
│   ├── number_property.mustache
│   └── string_property.mustache
├── Utilities
│   ├── NSString+RegExValidation.h
│   └── NSString+RegExValidation.m
├── _CLASSNAME_.h.mustache
└── _CLASSNAME_.m.mustache
```

In the above structure, you can distinguish 3 kind of files:

1. Files with two extensions : `.mustache` and another extension:
These files are processed on each meta Object you defined in your json description.
Exemple: _CLASSNAME_.h.mustache

2. Partials: they have only one extension `.mustache`. There are here to help you write your template and reduce duplication of code.

3. Other files will also be processed but only with replacement of the following placeholders in filename or content:
   - _CLASSNAME_
   - _PREFIX_
   - _YEAR_
   - _DATE_

**TODO***: define variables here again

This also means that you can override the default templates in specifying your own template directory with `--template` option.