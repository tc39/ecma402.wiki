This page tracks the status of both staged proposals and PRs.

Symbology:

- :heavy_check_mark: Done and Shipped
- :white_check_mark: Code-complete, but not shipped (behind flag, etc.)
- :hourglass: In progress (provide link to the tracking bug)
- :x: Not started (no tracking bug available)
- :heavy_minus_sign: Not applicable

### ECMA-402 PRs

Legend:

- **TC39**: TC39 consensus
- **402**: ECMA-402 consensus
- **Tests**: Test 262
- **MDN**: Documentation on MDN
- **SM**: SpiderMonkey (Firefox) implementation
- **V8**: V8 (Chrome) implementation

| Title | TC39 | 402 | Tests | MDN | SM | V8 | Comments |
|-------|------|-----|-------|-----|----|----|----------|
| [Normative: Add calendar and numberingSystem options][#175] | :x: | [:heavy_check_mark:][#175-ecma402] | [:hourglass:][#175-tests] | :x: | [:hourglass:](https://bugzilla.mozilla.org/show_bug.cgi?id=1560355) | [:hourglass:][#175-v8] |
| [Normative: Add dayPeriod option][#346] | [:heavy_check_mark:][#346-tc39] | [:heavy_check_mark:][#346-ecma402] | [:hourglass:][#346-tests] | :x: | [:hourglass:][#346-sm] | [:hourglass:][#346-v8] | Blocked by [ICU-20740](https://unicode-org.atlassian.net/browse/ICU-20740), [ICU-20741](https://unicode-org.atlassian.net/browse/ICU-20741) |
| [Normative: Add fractionalSecondDigits option][#347] | [:heavy_check_mark:][#347-tc39] | [:heavy_check_mark:][#347-ecma402] | [:hourglass:][#347-tests] | :x: | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1568134) | [:hourglass:][#347-v8] |
| [Normative: Allow calendar to determine choice of pattern][#349] | :x: | [:heavy_check_mark:][#349-ecma402] | [:hourglass:][#349-tests] | [:heavy_minus_sign:][#349-mdn] | :x: | [:hourglass:][#349-v8] |
| [Normative: Permit relatedYear and yearName in output][#351] | :x: | [:heavy_check_mark:][#351-ecma402] | [:hourglass:][#351-tests] | :x: | :x: | [:hourglass:][#351-v8] |



[#175]: https://github.com/tc39/ecma402/pull/175
[#175-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-05-09.md#normative-add-calendar-and-numberingsystem-options-175
[#175-tests]: https://github.com/tc39/test262/issues/2331
[#175-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9154
[#346]: https://github.com/tc39/ecma402/pull/346
[#346-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
[#346-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-add-dayperiod-option
[#346-tests]: https://github.com/tc39/test262/issues/2357
[#346-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1569103
[#346-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9283
[#347]: https://github.com/tc39/ecma402/pull/347
[#347-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
[#347-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-07-11.md#normative-add-fractionalseconddigits-option
[#347-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1568134
[#347-tests]: https://github.com/tc39/test262/issues/2356
[#347-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9284
[#349]: https://github.com/tc39/ecma402/pull/349
[#349-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-allow-calendar-to-determine-choice-of-pattern
[#349-tests]: https://github.com/tc39/test262/issues/2333
[#349-mdn]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-09-05.md#normative-allow-calendar-to-determine-choice-of-pattern-349
[#349-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9155
[#351]: https://github.com/tc39/ecma402/pull/351
[#351-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-permit-relatedyear-and-yearname-in-output
[#351-tests]: https://github.com/tc39/test262/issues/2332
[#351-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9155
