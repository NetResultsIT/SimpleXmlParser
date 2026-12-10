# SimpleXmlParser
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=NetResultsIT_SimpleXmlParser&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=NetResultsIT_SimpleXmlParser)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=NetResultsIT_SimpleXmlParser&metric=coverage)](https://sonarcloud.io/summary/new_code?id=NetResultsIT_SimpleXmlParser)
[![Coverage workflow](https://github.com/NetResultsIT/SimpleXmlParser/actions/workflows/coverage.yml/badge.svg)](https://github.com/NetResultsIT/SimpleXmlParser/actions/workflows/coverage.yml)

This is a simple QT-based class that parses XML document without the use of QtXml library
and allows searching of tags / attributes / nodes or notifying (via Signal / Slot mechanism) to the user.
It can be used adding text in one go or adding (and parsing) gradually.

## Tests
`tester/` (`simpleXmlParser.pro`) builds `xmlparsetest`, which checks the parser with `Q_ASSERT` (debug build) on
`testplan_76.xml` and `regression_tests.xml`: run it from `tester/`, it aborts at the first failed check.
`scripts/coverage.sh <build dir>` builds it with clang source-based coverage, runs it and writes the report of
`simplexmlparser_class/` into the build folder (needs clang and llvm; on Linux also `libclang-rt-dev`). The workflow
`.github/workflows/coverage.yml` runs it on every push to master and every pull request and sends the result to
SonarQube Cloud.
