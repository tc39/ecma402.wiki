This page tracks the status of both staged proposals and PRs.

Symbology:

- :heavy_check_mark: On release track unflagged; note release version
- :white_check_mark: Code-complete, but not shipped (behind flag, etc.)
- :hourglass: In progress (provide link to the tracking bug)
- :x: Not started (no tracking bug available)
- :heavy_minus_sign: Not applicable

### ECMA-402 PRs

Legend:

- **TC39**: TC39 consensus
- **402**: ECMA-402 consensus
- **Tests**: Test262
- **MDN**: Documentation on MDN
- **SM**: SpiderMonkey (Firefox) implementation
- **V8**: V8 (Chrome) implementation
- **JSC**: [JavaScriptCore](https://developer.apple.com/documentation/javascriptcore) implementation

#### Merged PRs

| PR   | Title                                                                | TC39                            | 402                                | Tests                            | MDN                                                                | SM                                 | V8                                  | JSC                                 |
| ---- | -------------------------------------------------------------------- | ------------------------------- | ---------------------------------- | -------------------------------- | ------------------------------------------------------------------ | ---------------------------------- | ----------------------------------- | ----------------------------------- |
| #175 | [Normative: Add calendar and numberingSystem options][#175]          | [:heavy_check_mark:][#175-tc39] | [:heavy_check_mark:][#175-ecma402] | [:heavy_check_mark:][#175-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/8) | [:heavy_check_mark:][#175-sm] (76) | [:heavy_check_mark:][#175-v8] (m80) | [:heavy_check_mark:][#175-jsc] (14) |
| #236 | [Normative: Support BigInt in NumberFormat and toLocaleString][#236] | [:heavy_check_mark:][#236-tc39] | [:heavy_check_mark:][#236-ecma402] | [:heavy_check_mark:][#236-tests] | [:heavy_check_mark:][#236-mdn]                                     | [:heavy_check_mark:][#236-sm] (70) | [:heavy_check_mark:][#236-v8] (m76) | [:heavy_check_mark:][#236-jsc] (14) |
| #349 | [Normative: Allow calendar to determine choice of pattern][#349]     | [:heavy_check_mark:][#349-tc39] | [:heavy_check_mark:][#349-ecma402] | [:heavy_check_mark:][#349-tests] | [:heavy_minus_sign:][#349-mdn]                                     | [:heavy_check_mark:][#349-sm]      | [:heavy_check_mark:][#349-v8] (m80) | [:heavy_check_mark:][#349-jsc]      |
| #351 | [Normative: Permit relatedYear and yearName in output][#351]         | [:heavy_check_mark:][#351-tc39] | [:heavy_check_mark:][#351-ecma402] | [:heavy_check_mark:][#351-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/9) | [:heavy_check_mark:][#351-sm]      | [:heavy_check_mark:][#351-v8] (m80) | [:heavy_check_mark:][#351-jsc]      |
| #430 | [Normative: Make @@toStringTag values more meaningful][#430]         | [:heavy_check_mark:][#430-tc39] | [:heavy_check_mark:][#430-ecma402] | [:heavy_check_mark:][#430-tests] | [:heavy_check_mark:][#430-mdn]                                     | [:heavy_check_mark:][#430-sm] (79) | [:heavy_check_mark:][#430-v8] (m85) | :heavy_check_mark: (14)             |
| #438 | [Normative: Update Table 4 Numbering systems][#438]                  | [:heavy_check_mark:][#438-tc39] | [:heavy_check_mark:][#438-ecma402] | [:heavy_check_mark:][#438-tests] | [:heavy_check_mark:][#438-mdn]                                     | [:heavy_check_mark:][#438-sm] (79) | :heavy_check_mark:                  | :heavy_check_mark:                  |
| #444 | [Normative: Add length property of RelativeTimeFormat][#444]         | [:heavy_check_mark:][#444-tc39] | [:heavy_check_mark:][#444-ecma402] | [:heavy_check_mark:][#444-tests] | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#444-sm]      | :heavy_check_mark:                  | :heavy_check_mark: (14)             |
| #487 | [Normative: Define @@toStringTag for Intl namespace object][#487]    | [:heavy_check_mark:][#487-tc39] | [:heavy_check_mark:][#487-ecma402] | [:heavy_check_mark:][#487-tests] | [:heavy_check_mark:][#487-mdn]                                     | [:heavy_check_mark:][#487-sm] (83) | [:heavy_check_mark:][#487-v8] (m86) | :heavy_check_mark: (14)             |
| #471 | [Normative: handle awkward rounding behavior][#471]                  | [:heavy_check_mark:][#471-tc39] | [:heavy_check_mark:][#471-ecma402] | [:heavy_check_mark:][#471-tests] | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#471-sm] (85) | [:heavy_check_mark:][#471-v8] (m88) | [:heavy_check_mark:][#471-jsc]      |
| #459 | [Normative: Allow Collator to get collation from option][#459]       | [:heavy_check_mark:][#459-tc39] | [:heavy_check_mark:][#459-ecma402] | [:heavy_check_mark:][#459-tests] | :heavy_check_mark:                                                 | [:heavy_check_mark:][#459-sm] (85) | [:heavy_check_mark:][#459-v8] (m86) | [:heavy_check_mark:][#459-jsc]      |

[#175]: https://github.com/tc39/ecma402/pull/175
[#175-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
[#175-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-05-09.md#normative-add-calendar-and-numberingsystem-options-175
[#175-tests]: https://github.com/tc39/test262/issues/2331
[#175-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1625975
[#175-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9154
[#175-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209784

| PR   | Title                                                                                                                    | TC39                             | 402                                | Tests                            | MDN                                                                | SM                                 | V8                                  | JSC                                   |
| ---- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | ---------------------------------- | -------------------------------- | ------------------------------------------------------------------ | ---------------------------------- | ----------------------------------- | ------------------------------------- |
| #347 | [Normative: Add fractionalSecondDigits option][#347]                                                                     | [:heavy_check_mark:][#347-tc39]  | [:heavy_check_mark:][#347-ecma402] | [:heavy_check_mark:][#347-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/5) | [:heavy_check_mark:][#347-sm] (84) | [:heavy_check_mark:][#347-v8] (m84) | [:heavy_check_mark:][#347-jsc] (14.1) |
| #346 | [Normative: Add dayPeriod option][#346]                                                                                  | [:heavy_check_mark:][#346-tc39]  | [:heavy_check_mark:][#346-ecma402] | [:heavy_check_mark:][#346-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/6) | [:heavy_check_mark:][#346-sm] (90) | [:heavy_check_mark:][#346-v8] (m92) | [:heavy_check_mark:][#346-jsc] (14.1) |
| #500 | [Normative: Use OrdinaryHasInstance in normative optional steps][#500]                                                   | [:heavy_check_mark: ][#500-tc39] | [:heavy_check_mark:][#500-ecma402] | [:heavy_check_mark:][#500-tests] | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#500-sm] (87) | [:heavy_check_mark:][#500-v8] (m90) | :heavy_check_mark:                    |
| #429 | [Normative: Do not allow duplicate variants within the `tlang` component of a `transformed_extensions`][#429]            | [:heavy_check_mark: ][#429-tc39] | [:heavy_check_mark:][#429-ecma402] | [:heavy_check_mark:][#429-tests] | [:heavy_check_mark:][#429-mdn]                                     | [:heavy_check_mark:][#429-sm] (83) | [:heavy_check_mark:][#429-v8] (m89) | [:heavy_check_mark:][#429-jsc] (14.1) |
| #573 | [Normative: Fix TimeZoneName issue in FormatDateTimePattern](https://github.com/tc39/ecma402/pull/573)                   | [:heavy_check_mark:][#573-tc39]  | [:heavy_check_mark:][#573-ecma402] | :heavy_check_mark:               | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#573-sm]      | [:heavy_check_mark:][#573-v8]       | [:heavy_check_mark:][#573-jsc]                       |
| #577 | [Normative: Add Lower case mapping definition in 6.1](https://github.com/tc39/ecma402/pull/577)                          | [:heavy_check_mark:][#577-tg1]   | [:heavy_check_mark:][#577-tg2]     | [:heavy_check_mark:][#577-tests] | :heavy_minus_sign:                                                 | :heavy_minus_sign:                 | :heavy_minus_sign:                  | :heavy_minus_sign:                    |
| #571 | [Normative: Add hourCycle to opt before passing to FormatMatcher](https://github.com/tc39/ecma402/pull/571)              | [:heavy_check_mark:][#571-tc39]  | [:heavy_check_mark:][#571-ecma402] | [:heavy_check_mark:][#571-tests] | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#571-sm]      | [:heavy_check_mark:][#571-v8]                      | [:heavy_check_mark:][#571-jsc]                       |
| #572 | [Normative: Fix spec bugs in numberformat.html caused by Unified NumberFormat](https://github.com/tc39/ecma402/pull/572) | [:heavy_check_mark:][#572-tc39]  | [:heavy_check_mark:][#572-ecma402] | :x:                | :heavy_minus_sign:                                                 | [:heavy_check_mark:][#572-sm]      | [:heavy_check_mark:][#572-v8]       | [:heavy_check_mark:][#572-jsc]                       |
| #614 | [Normative: Add new numbering system "tnsa"](https://github.com/tc39/ecma402/pull/614)                                   | [:heavy_check_mark:][#614-tc39]  | [:heavy_check_mark:][#614-ecma402] | [:heavy_check_mark:][#614-tests] | [:heavy_check_mark:][#614-mdn]                                     | [:heavy_check_mark:][#614-sm] (96) | :heavy_check_mark: (m103)           | :heavy_check_mark:                    |
| #622 | [Normative: add intl-displaynames-v2](https://github.com/tc39/ecma402/pull/622#)                                         | :heavy_check_mark:               | [:heavy_check_mark:][#622-ecma402] | [:heavy_check_mark:][#622-tests] | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DisplayNames/DisplayNames) | [:heavy_check_mark:][#622-sm] (91) | :heavy_check_mark:(m95)             | :heavy_check_mark:(15.4)              |

| PR   | Title                                                                                                                          | TC39                             | 402                                | Tests                            | MDN                                                             | SM                                  | V8                                   | JSC                            |
| ---- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | ---------------------------------- | -------------------------------- | --------------------------------------------------------------- | ----------------------------------- | ------------------------------------ | ------------------------------ |
| #647 | [Normative: Disallow '\_' for calendar , referring to UTS35](https://github.com/tc39/ecma402/pull/647#)                        | [:heavy_check_mark:][#647-tc39]  | [:heavy_check_mark:][#647-ecma402] | [:heavy_check_mark:][#647-tests] | :heavy_minus_sign:                                                             | :heavy_check_mark:                  | :heavy_check_mark:                   | :heavy_check_mark:             |
| #701 | [Normative: Remove order check in PartitionDateTimeRangePattern](https://github.com/tc39/ecma402/pull/701)                     | [:heavy_check_mark:][#701-tc39]  | [:heavy_check_mark:][#701-ecma402] | :heavy_check_mark:               | :heavy_minus_sign:                                              | [:heavy_check_mark:][#701-sm] (105) | :heavy_check_mark:                   | :heavy_check_mark:             |
| #708 | [Normative: Add "microsecond" and "nanosecond" to IsSanctionedSingleUnitIdentifier ](https://github.com/tc39/ecma402/pull/708) | [:heavy_check_mark: ][#708-tc39] | [:heavy_check_mark:][#708-ecma402] | [:heavy_check_mark:][#708-tests] | :heavy_minus_sign:                                              | [:heavy_check_mark:][#708-sm] (108) | [:heavy_check_mark:][#708-v8] (m107) | [:heavy_check_mark:][#708-jsc] |
| #714 | [Normative: Add new numbering systems "kawi" and "nagm"](https://github.com/tc39/ecma402/pull/714)                             | [:heavy_check_mark: ][#714-tc39] | [:heavy_check_mark:][#714-ecma402] | [:heavy_check_mark:][#714-tests] | :heavy_minus_sign:                                              | :heavy_check_mark:       | [:heavy_check_mark:][#714-v8] (m110) | :heavy_check_mark:             |
| #724 | [Normative: Canonicalise "GMT" to "UTC"](https://github.com/tc39/ecma402/pull/724)                                             | [:heavy_check_mark:][#724-tc39]  | [:heavy_check_mark:][#724-ecma402] | [:heavy_check_mark:][#724-tests] | :heavy_minus_sign:                                              | :heavy_check_mark:                  | :heavy_check_mark:                   | :heavy_check_mark:             |
| #729 | [Normative: Correct Gregorian calendar BC(E) era to signed years less than 1 AD ](https://github.com/tc39/ecma402/pull/729)    | [:heavy_check_mark: ][#729-tc39] | [:heavy_check_mark:][#729-ecma402] | [:heavy_check_mark:][#729-tests] | :heavy_minus_sign:                                              | :heavy_minus_sign:                  | :heavy_minus_sign:                   | :heavy_minus_sign:             |
| #768 | [Normative: Reorder NF resolved option "roundingPriority"](https://github.com/tc39/ecma402/pull/768)                           | :heavy_check_mark:               | [:heavy_check_mark:][#768-ecma402] | [:heavy_check_mark:][#768-tests] | :heavy_check_mark:                                              | [:heavy_check_mark:][#768-sm] (125) | [:heavy_check_mark:][#768-v8] (m117) | [:heavy_check_mark:][#768-jsc] |
| #786 | [Normative: raised maximum fractional digits from 20 to 100](https://github.com/tc39/ecma402/pull/786)                         | :heavy_check_mark:               | [:heavy_check_mark:][#786-ecma402] | [:heavy_check_mark:][#786-tests] | [:heavy_check_mark:](https://github.com/mdn/content/pull/33357) | [:heavy_check_mark:][#786-sm] (121) | [:heavy_check_mark:][#786-v8] (m117) | [:heavy_check_mark:][#786-jsc] |
| #709 | [Normative: Read date-time options only once when creating DateTimeFormat objects](https://github.com/tc39/ecma402/pull/709)   | :heavy_check_mark:               | [:heavy_check_mark:][#709-ecma402] | [:heavy_check_mark:][#709-tests] | :x:                                                             | [:heavy_check_mark:][#709-sm] (121) | [:heavy_check_mark:][#709-v8] (m117) | [:heavy_check_mark:][#709-jsc] |
| #758 | [Normative: Change the hourCycle default logic](https://github.com/tc39/ecma402/pull/758)                                      | :heavy_check_mark:               | [:heavy_check_mark:][#758-ecma402] | [:heavy_check_mark:][#758-tests] | [:heavy_check_mark:](https://github.com/mdn/content/pull/33343) | :heavy_check_mark:                  | [:heavy_check_mark:][#758-v8] (m124) | :heavy_check_mark:             |

| PR   | Title                                                                                                                                                                                           | TC39                            | 402                                | Tests                            | MDN                                                             | SM                                  | V8                                   | JSC                            |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------- | -------------------------------- | --------------------------------------------------------------- | ----------------------------------- | ------------------------------------ | ------------------------------ |
| #780 | [Normative: Added note about sets of locales for web browser implementations needing to not change as a result of user behaviour][#780]                                                         | :heavy_check_mark:              | :heavy_check_mark:                 | :x:                              | :x:                                                             | :x:                                 | :x:                                  | :x:                            |
| #788 | [Normative: Allow UTC offset time zones](https://github.com/tc39/ecma402/pull/788)                                                                                                              | :heavy_check_mark:              | [:heavy_check_mark:][#788-ecma402] | [:heavy_check_mark:][#788-tests] | [:heavy_check_mark:](https://github.com/mdn/content/pull/33341) | [:heavy_check_mark:][#788-sm] (121) | [:heavy_check_mark:][#788-v8] (m120) | :heavy_check_mark: (17.4)      |
| #811 | [Normative: Fix order of rounding\* option reads and resolvedOptions()](https://github.com/tc39/ecma402/pull/811)                                                                               | :heavy_check_mark:              | [:heavy_check_mark:][#811-ecma402] | [:heavy_check_mark:][#811-tests] | :heavy_check_mark:                                              | [:heavy_check_mark:][#811-sm] (125) | [:heavy_check_mark:][#811-v8] (m120) | [:heavy_check_mark:][#811-jsc] |
| #833 | [Normative: Allow locale based ignorePunctuation default](https://github.com/tc39/ecma402/pull/833)                                                                                             | :heavy_check_mark:              | [:heavy_check_mark:][#833-ecma402] | [:heavy_check_mark:][#833-tests] | [:heavy_check_mark:](https://github.com/mdn/content/pull/33338) | [:heavy_check_mark:][#833-sm] (121) | [:heavy_check_mark:][#833-v8] (m119) | :heavy_check_mark:             |
| #846 | [Normative: Canonicalize value of extension in ApplyUnicodeExtensionToTag](https://github.com/tc39/ecma402/pull/846)                                                                            | :heavy_check_mark:              | [:heavy_check_mark:][#846-ecma402] | [:heavy_check_mark:][#846-tests] | :heavy_minus_sign:                                              | :heavy_check_mark:                  | :heavy_check_mark:                   | :heavy_check_mark:             |
| #877 | [Normative: specify time zone ID requirements to reduce divergence between engines](https://github.com/tc39/ecma402/pull/877)                                                                   | [:heavy_check_mark:][#877-tc39] | [:heavy_check_mark:][#877-ecma402] | [:heavy_check_mark:][#877-tests] | [:heavy_check_mark:][#877-mdn]                                  | [:heavy_check_mark:][#877-sm] (135) | :x:                                  | :heavy_check_mark: |
| #881 | [Normative: Canonicalize value of extension in ApplyUnicodeExtensionToTag ](https://github.com/tc39/ecma402/pull/881)                                                                           | :heavy_check_mark:              | [:heavy_check_mark:][#881-ecma402] | [:heavy_check_mark:][#881-tests] | :x:                                                             | :heavy_check_mark:                  |       :heavy_check_mark:    | :heavy_check_mark: |
| #918 | [Normative: Explicitly designate sort order for plural categories returned by Intl.PluralRules.prototype.resolvedOptions](https://github.com/tc39/ecma402/pull/918)                             | :heavy_check_mark:              | [:heavy_check_mark:][#918-ecma402] | [:heavy_check_mark:][#918-tests] | :x:                                                             | [:heavy_check_mark:][#918-sm] (135) | [:heavy_check_mark:][#918-v8] (132)  | [:white_check_mark:][#918-jsc] |
| #919 | [Normative: Fix bug with RelativeTimeFormat and DateTimeFormat not correctly passing "numberingSystem" option to NumberFormat](https://github.com/tc39/ecma402/pull/919)                        | :heavy_check_mark:              | [:heavy_check_mark:][#919-ecma402] | [:heavy_check_mark:][#919-tests] | :x:                                                             | :heavy_check_mark:                  | [:heavy_check_mark:][#919-v8]        | :heavy_check_mark: |
| #922 | [Normative: Allow use of non-ISO 4217 data in CurrencyDigits AO ](https://github.com/tc39/ecma402/pull/922)                                                                                     | :heavy_check_mark:              | [:heavy_check_mark:][#922-ecma402] | [:heavy_check_mark:][#922-tests] | :x:                                                             | :heavy_check_mark:                  | :heavy_check_mark:                   | :heavy_check_mark: |
| #925 | [Normative: When formatting currency values, only use data on the number of minor units used to display that currency when using standard notation. ](https://github.com/tc39/ecma402/pull/925) | :heavy_check_mark:              | [:heavy_check_mark:][#925-ecma402] | [:heavy_check_mark:][#925-tests] | :x:                                                             | [:heavy_check_mark:][#925-sm] (135) | [:heavy_check_mark:][#925-v8] (132)  | :heavy_check_mark: |

| PR   | Title                                                         | TC39                           | 402                            | Tests                     | MDN | SM  | V8  | JSC |
| ---- | ------------------------------------------------------------- | ------------------------------ | ------------------------------ | ------------------------- | --- | --- | --- | --- |
| #929 | [Normative: Add 8 new numbering systems for Unicode 16][#929] | [:heavy_check_mark:][#929-tc39]  | [:heavy_check_mark:][#929-402] | [:heavy_check_mark:][#929-tests]                     | :x: | [:heavy_check_mark:][#929-sm] (134) | [:heavy_check_mark:][#929-v8] (m143) | :heavy_check_mark:(26.0) |
| #943 | [Normative: add Intl.DurationFormat][#943]                    | [:heavy_check_mark:][#943-tc39]   | [:heavy_check_mark:][#943-402] | [:heavy_check_mark:][#943-test262]                    | [:heavy_check_mark:][#943-mdn] | [:heavy_check_mark:][#943-sm] (136) | [:heavy_check_mark:][#943-v8] (129)| [:heavy_check_mark:][#943-jsc](16.4) |
| #960 | [Normative: Add get Locale.prototype.variants][#960]          | [:heavy_check_mark:][#960-tc39]             | [:heavy_check_mark:][#960-ecma402]             | [:heavy_check_mark:][#960-tests]                       | [:heavy_check_mark:](https://github.com/mdn/content/pull/40497) | [:heavy_check_mark:][#960-sm] (141) | [:heavy_check_mark:][#960-v8](m149) | [:heavy_check_mark:][#960-jsc](26.0) |
| #989 | [Normative: add notation to PluralRules][#989]                | [:heavy_check_mark:][#989-tg1] | [:heavy_check_mark:][#989-tg2] | [:heavy_check_mark:][#989-tests] | :x: | [:heavy_check_mark:][#989-sm] (149) | [:heavy_check_mark:][#989-v8] (m143) | [:heavy_check_mark:][#989-jsc](26.0) |
| #1015 | [Normative: Add missing name property for %IntlSegmentsPrototype%[%Symbol.iterator%]][#1015]       | [:heavy_check_mark:][#1015-tc39] | [:heavy_check_mark:][#1015-ecma402] | [:heavy_check_mark:][#1015-tests]  | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| #1019 | [Normative: Add CompactDisplay slot to Intl.PluralRules][#1019]                                | :heavy_check_mark:  | [:heavy_check_mark:][#1019-ecma402] | :x:   | :x: | [:heavy_check_mark:][#1019-sm] (149) |  [:heavy_check_mark:][#1019-v8] (m143) | [:white_check_mark:][#1019-jsc] |
| #1032 | [Normative: In PluralRules, set compactDisplay only if notation is "compact" ][#1032]             | :heavy_check_mark:  | [:heavy_check_mark:][#1032-ecma402] | :x:   | :x: | [:heavy_check_mark:][#1032-sm] (149) | [:heavy_check_mark:][#1032-v8] (m143) | [:white_check_mark:][#1032-jsc] |
| #1026 | [Normative: Make Intl.PluralRules ResolvePlural and associated AOs take Intl mathematical values rather than Numbers ][#1026]             | [:heavy_check_mark:][#1026-tc39]  | [:heavy_check_mark:][#1026-ecma402] | :x:   | :x: | [:heavy_check_mark:][#1026-sm] (149) | :x: | :x: |
| #942  | [Normative: Intl Locale API proposal for Stage 4][#942]                                            | [:heavy_check_mark:][#942-tc39]  | [:heavy_check_mark:][#942-ecma402] | [:heavy_check_mark:][localeinfo-test262]   | [:heavy_check_mark:][localeinfo-mdn] | [:heavy_check_mark:][localeinfo-sm] (153) | [:heavy_check_mark:][localeinfo-v8] (m99) | [:heavy_check_mark:][localeinfo-jsc] (15.4) |
| #1035 | [Normative: Add 1 new numbering system "tols" for Unicode 17][#1035]                               | [:heavy_check_mark:][#1035-tc39] | [:heavy_check_mark:][#1035-402] | [:heavy_check_mark:][#1035-tests] | :x: | :x: | :x: | :x: |
| #1051 | [Normative: Call RegionPreference in WeekInfoOfLocale][#1051]                                      | :heavy_check_mark: | [:heavy_check_mark:][#1051-ecma402] | :x: | :x: | :x: | :x: | :x: |
| #1072 | [Normative: Don't fall back to default locale in Locale.p.getCollations()][#1072]                  | :heavy_check_mark: | [:heavy_check_mark:][#1072-ecma402] | [:hourglass:][#1072-tests] | :x: | :x: | :x: | :x: |
| #1086 | [Normative: Take language subtag into account in locale hour cycle and calendar lookup][#1086]     | :heavy_check_mark: | [:heavy_check_mark:][#1086-402] | :x: | :x: | :x: | :x: | :x: |

#### Open PRs

| PR | Title | TC39 | 402 | Tests | MDN | SM | V8 | JSC | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #1074 | [Normative: Allow Locale.p.getNumberingSystems to return >1 item][#1074] | :heavy_check_mark: | [:heavy_check_mark:][#1074-ecma402] | [:hourglass:][#1074-tests] | :x: | :x: | :x: | :x: | Approved at 2026-07 plenary (notes pending); not yet merged |
| #1059 | [Normative: Align RegionPreference and CanonicalUnicodeSubdivision with UTS 35][#1059] | :x: | :x: | :x: | :x: | :x: | :x: | :x: | TG2 2026-06: needs a broader proposal, not a normative PR ([notes][#1059-ecma402]) |
| #1044 | [Normative: Temporal and Intl Era/Month Code stage 4][#1044] | [:heavy_check_mark:][#1044-tc39] | :x: | [:heavy_check_mark:](https://github.com/tc39/test262/issues/4611) | [:heavy_check_mark:][era-monthcode-mdn] | :heavy_check_mark: (139) | :heavy_check_mark: (m144) | [:white_check_mark:][era-monthcode-jsc] | Ships via Temporal |
| #1022 | [Normative: Increase limits on Intl MV and explicitly limit significant digits][#1022] | :x: | :x: | :x: | :x: | :x: | :x: | :x: | |
| #956 | [Normative: Update String toLocale{Lower,Upper}Case to ResolveLocale with best-fit matching][#956] | :x: | :x: | :x: | :x: | :x: | :x: | :x: | |

[#1086]: https://github.com/tc39/ecma402/pull/1086
[#1086-402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-07-09.md#pr-1086-take-language-subtag-into-account-in-locale-hour-cycle-lookup--scope-expansion-of-the-two-tiered-lookup-algorithm-to-include-calendarsoflocale
[#1074]: https://github.com/tc39/ecma402/pull/1074
[#1074-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-06-11.md#normative-allow-localepgetnumberingsystems-to-return-1-item
[#1074-tests]: https://github.com/tc39/test262/pull/5067
[#1072]: https://github.com/tc39/ecma402/pull/1072
[#1072-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-06-11.md#normative-avoid-default-locale-fallback-within-localepgetcollations
[#1072-tests]: https://github.com/tc39/test262/pull/5021
[#1059]: https://github.com/tc39/ecma402/pull/1059
[#1059-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-06-11.md#normative-synchronize-regionpreference-and-canonicalunicodesubdivision-with-uts-35-standards
[#1051]: https://github.com/tc39/ecma402/pull/1051
[#1051-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-06-11.md#normative-invoke-regionpreference-during-weekinfooflocale
[#1044]: https://github.com/tc39/ecma402/pull/1044
[#1044-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-03/march-10.md#introducing-intl-eramonth-code-for-stage-4
[#1022]: https://github.com/tc39/ecma402/pull/1022
[#956]: https://github.com/tc39/ecma402/pull/956
[#236]: https://github.com/tc39/ecma402/pull/236
[#236-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-03/mar-27.md#bigint-function-parameter-overloading-and-intlnumberformatprototypeformat
[#236-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-02-21.md
[#236-mdn]: https://bugzilla.mozilla.org/show_bug.cgi?id=1543677#c7
[#236-tests]: https://github.com/tc39/test262/pull/2126
[#236-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1543677
[#236-v8]: https://chromium-review.googlesource.com/c/v8/v8/+/1575019
[#236-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209782
[#346]: https://github.com/tc39/ecma402/pull/346
[#346-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
[#346-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-add-dayperiod-option
[#346-tests]: https://github.com/tc39/test262/issues/2357
[#346-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645115
[#346-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9283
[#346-jsc]: https://trac.webkit.org/changeset/267454/webkit
[#347]: https://github.com/tc39/ecma402/pull/347
[#347-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
[#347-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-07-11.md#normative-add-fractionalseconddigits-option
[#347-jsc]: https://trac.webkit.org/changeset/266170/webkit
[#347-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645107
[#347-tests]: https://github.com/tc39/test262/issues/2356
[#347-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9284
[#349]: https://github.com/tc39/ecma402/pull/349
[#349-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
[#349-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-allow-calendar-to-determine-choice-of-pattern
[#349-tests]: https://github.com/tc39/test262/issues/2333
[#349-mdn]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-09-05.md#normative-allow-calendar-to-determine-choice-of-pattern-349
[#349-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1591664 "Firefox 73"
[#349-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9155
[#349-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209783
[#351]: https://github.com/tc39/ecma402/pull/351
[#351-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
[#351-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-permit-relatedyear-and-yearname-in-output
[#351-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1591664 "Firefox 73"
[#351-tests]: https://github.com/tc39/test262/issues/2332
[#351-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9155
[#351-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209783
[#429]: https://github.com/tc39/ecma402/pull/429
[#429-tc39]: https://github.com/tc39/ecma402/pull/429#issuecomment-767117281
[#429-ecma402]: https://github.com/tc39/ecma402/pull/429#issuecomment-760490612
[#429-tests]: https://github.com/tc39/test262/pull/2858
[#429-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670165
[#429-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11039
[#429-jsc]: https://trac.webkit.org/changeset/268318/webkit
[#429-mdn]: https://github.com/tc39/ecma402-mdn/issues/18
[#430]: https://github.com/tc39/ecma402/pull/430
[#430-tc39]: https://github.com/tc39/notes/blob/master/meetings/2020-06/june-1.md#ecma402-status-update
[#430-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-05-21.md#normative-make-tostringtag-values-more-meaningful-430
[#430-tests]: https://github.com/tc39/test262/pull/2634
[#430-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1642962
[#430-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10554
[#430-mdn]: https://github.com/tc39/ecma402-mdn/issues/15
[#438]: https://github.com/tc39/ecma402/pull/438
[#438-tc39]: https://github.com/tc39/notes/blob/master/meetings/2020-06/june-1.md#ecma402-status-update
[#438-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-05-21.md#update-table-4-numbering-systems-with-simple-digit-mappings-437
[#438-tests]: https://github.com/anba/test262/commit/75aad9c8d88022389080c26972b9fb74c6f6fe5c
[#438-mdn]: https://github.com/tc39/ecma402-mdn/issues/16
[#438-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1413504
[#444]: https://github.com/tc39/ecma402/pull/444
[#444-tc39]: https://github.com/tc39/notes/blob/master/meetings/2020-06/june-1.md#ecma402-status-update
[#444-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-06-11.md#proposal-and-pr-progress-tracking
[#444-tests]: https://github.com/tc39/test262/issues/2861
[#444-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645118
[#459]: https://github.com/tc39/ecma402/pull/459
[#459-tc39]: https://github.com/tc39/notes/blob/master/meetings/2020-07/july-20.md#ecma402-update
[#459-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-07-09.md#normative-allow-collator-to-get-collation-from-option-459
[#459-tests]: https://github.com/tc39/test262/pull/2849
[#459-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670062
[#459-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10732
[#459-jsc]: https://trac.webkit.org/changeset/267102/webkit
[#471]: https://github.com/tc39/ecma402/pull/471
[#471-tc39]: https://github.com/tc39/notes/blob/master/meetings/2020-07/july-20.md#handle-awkward-rounding-behaviour
[#471-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-07-09.md#normative-handle-awkward-rounding-behavior-471
[#471-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1662977
[#471-tests]: https://github.com/tc39/test262/pull/2830
[#471-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10844
[#471-jsc]: https://bugs.webkit.org/show_bug.cgi?id=216760
[#487]: https://github.com/tc39/ecma402/pull/487
[#487-tc39]: https://github.com/tc39/ecma262/pull/2057#issuecomment-661259830
[#487-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2020-08-13.md#normative-define-tostringtag-for-intl-namespace-object-487
[#487-tests]: https://github.com/tc39/test262/pull/2712
[#487-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670053
[#487-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10744
[#487-mdn]: https://github.com/tc39/ecma402-mdn/issues/15
[#500]: https://github.com/tc39/ecma402/pull/500
[#500-tc39]: https://github.com/tc39/ecma402/pull/500#issuecomment-767114896
[#500-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2021-01-14.md#normative-use-ordinaryhasinstance-in-normative-optional-steps-500
[#500-tests]: https://github.com/tc39/test262/pull/2949
[#500-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670055
[#500-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10981
[#571-tc39]: https://github.com/tc39/notes/blob/main/meetings/2021-05/may-25.md#ecma402-status-update
[#571-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2021-06-03.md#normative-add-hourcycle-to-opt-before-passing-to-formatmatcher
[#571-tests]: https://github.com/tc39/test262/pull/3885
[#571-sm]: https://github.com/tc39/ecma402/pull/571#issuecomment-850268264
[#571-v8]: https://github.com/tc39/ecma402/pull/571#issuecomment-850268264
[#571-jsc]: https://github.com/tc39/ecma402/pull/571#issuecomment-850268264
[#572-tc39]: https://github.com/tc39/ecma402/pull/572#issuecomment-884719784
[#572-ecma402]: https://github.com/tc39/ecma402/pull/572#issuecomment-854216230
[#572-sm]: https://github.com/tc39/ecma402/pull/572
[#572-v8]: https://github.com/tc39/ecma402/pull/572
[#572-jsc]: https://github.com/tc39/ecma402/pull/572
[#573-tc39]: https://github.com/tc39/ecma402/pull/573#issuecomment-854047479
[#573-ecma402]: https://github.com/tc39/ecma402/pull/573#issuecomment-854047629
[#573-sm]: https://github.com/tc39/ecma402/pull/573#issuecomment-837181180
[#573-v8]: https://github.com/tc39/ecma402/pull/573#issuecomment-837181180
[#573-jsc]: https://github.com/tc39/ecma402/pull/573#issuecomment-837181180
[#577-tg1]: https://github.com/tc39/ecma402/pull/577#issuecomment-884652312
[#577-tg2]: https://github.com/tc39/ecma402/pull/577#issuecomment-854216625
[#577-tests]: https://github.com/tc39/test262/blob/main/test/intl402/language-tags-invalid.js
[#614-mdn]: https://github.com/mdn/content/pull/17344
[#614-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-01-13.md#normative-add-new-numbering-system-tnsa
[#614-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-01/jan-24.md#ecma402-update
[#614-tests]: https://github.com/tc39/test262/pull/3572
[#614-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1738422
[#622-ecma402]: https://github.com/tc39/ecma402/pull/647#issuecomment-1067698358
[#622-tests]: https://github.com/tc39/test262/pull/3115
[#622-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1693575
[#647-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-01/jan-24.md#ecma402-update
[#647-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2022-03-17.md#normative-disallow-_-for-calendar--referring-to-uts35
[#647-tests]: https://github.com/tc39/test262/blob/main/test/intl402/DisplayNames/prototype/of/type-calendar-invalid.js
[#701-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-09/sep-13.md#ecma-402-status-update
[#701-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-07-07.md#relax-the-ordering-requirement-on-formatrange-and-selectrange-functions
[#701-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1780545
[#708-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-09/sep-13.md#ecma-402-status-update
[#708-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-09-01.md#normative-add-microsecond-and-nanosecond-to-issanctionedsingleunitidentifier-708
[#708-tests]: https://github.com/tc39/test262/pull/3713
[#708-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1799859
[#708-v8]: https://bugs.chromium.org/p/chromium/issues/detail?id=1355737
[#708-jsc]: https://commits.webkit.org/254791@main
[#709-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-04-06.md#normative-read-date-time-options-only-once-when-creating-datetimeformat-objects-709
[#709-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1855746
[#709-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=13908
[#709-jsc]: https://commits.webkit.org/266879@main
[#709-tests]: https://github.com/tc39/test262/pull/3768
[#714-tests]: https://github.com/tc39/test262/pull/3883
[#714-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-11/nov-29.md#conclusiondecision
[#714-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-11-03.md#normative-add-new-numbering-systems-kawi-and-nagm-714
[#714-v8]: https://bugs.chromium.org/p/chromium/issues/detail?id=1371208
[#724-tc39]: https://github.com/tc39/notes/blob/main/meetings/2022-11/nov-29.md#conclusiondecision
[#724-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-11-03.md#normative-canonicalise-gmt-to-utc-724
[#724-tests]: https://github.com/tc39/test262/pull/4328
[#729-tc39]: https://github.com/tc39/notes/blob/main/meetings/2023-01/jan-30.md#ecma402-status-updates
[#729-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2022-12-08.md#normative-correct-gregorian-calendar-bce-era-to-signed-years-less-than-1-ad-729
[#729-tests]: https://github.com/tc39/test262/pull/3722
[#758-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-04-06.md#normative-change-the-hourcycle-default-logic-758
[#758-tests]: https://github.com/tc39/test262/pull/3885
[#758-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=14542
[#768-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-06-29.md#normative-reorder-nf-resolved-option-roundingpriority
[#768-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1884206
[#768-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=14169
[#768-jsc]: https://commits.webkit.org/267123@main
[#768-tests]: https://github.com/tc39/test262/pull/3911
[#780]: https://github.com/tc39/ecma402/pull/780
[#786-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1855747
[#786-jsc]: https://github.com/WebKit/WebKit/commit/d4b49d3314c109f14fd981616cdb72c693cd2865
[#786-tests]: https://github.com/tc39/test262/pull/3875
[#786-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=14170
[#786-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-06-01.md#normative-raised-maximum-fractional-digits-from-20-to-100-786
[#788-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-09-07.md#normative-allow-utc-offset-time-zones-788
[#788-tests]: https://github.com/tc39/test262/pull/3917
[#788-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1856291
[#788-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=14342
[#811-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-08-03.md#normative-fix-order-of-rounding-option-reads-and-resolvedoptions-811
[#811-tests]: https://github.com/tc39/test262/pull/3911
[#811-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1884206
[#811-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=14308
[#811-jsc]: https://commits.webkit.org/269501@main
[#833-tests]: https://github.com/tc39/test262/pull/3922
[#833-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1855749
[#833-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=13204
[#833-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2023-12-14.md#normative-allow-locale-based-ignorepunctuation-default-833
[#846-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-01-18.md#normative-canonicalize-value-of-extension-in-applyunicodeextensiontotag-846
[#846-tests]: https://github.com/tc39/test262/pull/4014
[#877-tc39]: https://github.com/tc39/ecma402/pull/877#issuecomment-2237364378
[#877-mdn]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#time_zones_and_offsets
[#877-ecma402]: https://github.com/tc39/ecma402/pull/877#issuecomment-2033065976
[#877-tests]: https://github.com/tc39/test262/pull/4437
[#877-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1930466
[#881-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-04-25.md#normative-canonicalize-value-of-extension-in-applyunicodeextensiontotag-881
[#881-tests]: https://github.com/tc39/test262/pull/4014
[#918-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-08-22.md#explicitly-designate-sort-order-for-plural-categories
[#918-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1930465
[#918-v8]: https://issues.chromium.org/issues/372722562
[#918-tests]: https://github.com/tc39/test262/pull/4276
[#918-jsc]: https://bugs.webkit.org/show_bug.cgi?id=284089
[#919-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-08-22.md#fix-bug-with-relativetimeformat-not-correctly-passing-numberingsystem-option
[#919-v8]: https://issues.chromium.org/issues/372731679
[#919-tests]: https://github.com/tc39/test262/pull/4276

[#922-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-09-26.md#normative-allow-use-of-non-iso-4217-data-in-currencydigits-ao-922
[#922-tests]: https://github.com/tc39/test262/pull/4285
[#925-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-09-26.md#normative-when-formatting-currency-values-only-use-data-on-the-number-of-minor-units-used-to-display-that-currency-when-using-standard-notation-925
[#925-tests]: https://github.com/tc39/test262/pull/4274
[#925-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1930464
[#925-v8]: https://issues.chromium.org/issues/372731679
[#929]: https://github.com/tc39/ecma402/pull/929
[#929-402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-12-19.md#normative-add-8-new-numbering-systems-for-unicode-16-929
[#929-tests]: https://github.com/tc39/test262/pull/4560
[#929-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-05/may-28.md#normative-add-8-new-numbering-systems-for-unicode-16-ecma402929
[#929-v8]: https://issues.chromium.org/issues/399734006
[#929-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1927706
[#942]: https://github.com/tc39/ecma402/pull/942
[#943]: https://github.com/tc39/ecma402/pull/943
[#943-test262]: https://github.com/tc39/test262/tree/main/test/intl402/DurationFormat
[#943-v8]: https://chromestatus.com/feature/5193021205774336
[#943-jsc]: https://github.com/WebKit/WebKit/commit/0a1408274330aa1999490790cee7d2b9b3b8ac2b
[#943-402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2024-11-25.md#intl-durationformat-for-stage-4
[#943-tc39]:  https://github.com/tc39/notes/blob/main/meetings/2024-12/december-02.md#intldurationformat-for-stage-4
[#943-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1933303
[#943-mdn]: https://github.com/mdn/content/pull/11817
[#960]: https://github.com/tc39/ecma402/pull/960
[#960-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-05-08.md#normative-add-localeprototypegetvariants-960
[#960-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-05/may-28.md#normative-add-intllocaleprototypevariants-ecma402960
[#960-tests]: https://github.com/tc39/test262/pull/4474
[#960-v8]: https://chromestatus.com/feature/4709921706868736
[#960-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1970161
[#960-jsc]: https://github.com/WebKit/WebKit/commit/b8b32fe6a3c5cdaf94eab51e0dfef07620ac170e
[#989]: https://github.com/tc39/ecma402/pull/989
[#989-tg1]: https://github.com/tc39/ecma402/pull/989#issuecomment-2802253182
[#989-tg2]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-04-03.md#normative-add-notation-to-pluralrules-989
[#989-tests]: https://github.com/tc39/test262/pull/4455
[#989-v8]: https://g-issues.chromium.org/issues/452130289
[#989-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1970162
[#989-jsc]: https://github.com/WebKit/WebKit/commit/5feaca187db84f5193c53a2518afa95930d6819d
[#1015]: https://github.com/tc39/ecma402/pull/1015
[#1015-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-07-17.md#normative-add-missing-name-property-for-intlsegmentsprototypesymboliterator-1015
[#1015-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-07/july-28.md#missing-name-property-for-intlsegmentsprototypesymboliterator
[#1015-tests]: https://github.com/tc39/test262/pull/4635
[#1019]: https://github.com/tc39/ecma402/pull/1019
[#1019-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-08-14.md#normative-add-compactdisplay-slot-to-intlpluralrules-1019
[#1019-v8]: https://g-issues.chromium.org/issues/452130289
[#1019-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1970162
[#1019-jsc]: https://bugs.webkit.org/show_bug.cgi?id=317085
[#1026]:  https://github.com/tc39/ecma402/pull/1026
[#1026-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1991475
[#1026-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-09/september-22.md#normative-make-intlpluralrules-resolveplural-and-associated-aos-take-intl-mathematical-values-rather-than-numbers
[#1026-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-09-11.md#normative-make-intlpluralrules-resolveplural-and-associated-aos-take-intl-mathematical-values-rather-than-numbers-1026
[#1032]: https://github.com/tc39/ecma402/pull/1032
[#1032-v8]: https://g-issues.chromium.org/issues/452130289
[#1032-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1970162
[#1032-jsc]: https://bugs.webkit.org/show_bug.cgi?id=317534
[#1032-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-11-06.md#normative-in-pluralrules-set-compactdisplay-only-if-notation-is-compact-1032
[#1035]: https://github.com/tc39/ecma402/pull/1035
[#1035-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-01/january-20.md#normative-add-1-new-numbering-system-tols-for-unicode-17-1035
[#1035-402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-01-08.md#normative-add-1-new-numbering-system-tols-for-unicode-17-1035
[#1035-tests]: https://github.com/tc39/test262/pull/4899
[#942-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-11/november-18.md#intl-locale-info-api-for-stage-4
[#942-ecma402]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2025-10-13.md#intl-locale-info-for-stage-4-1

### Finished Proposals

- [2020 Edition](https://github.com/tc39/ecma402/wiki/Finished-Proposals-&-Issues#2020-edition)
- [2021 Edition](https://github.com/tc39/ecma402/wiki/Finished-Proposals-&-Issues#2021-edition)
- [2022 Edition](https://github.com/tc39/ecma402/wiki/Finished-Proposals-&-Issues#2022-edition)
- [2023 Edition](https://github.com/tc39/ecma402/wiki/Finished-Proposals-&-Issues#2023-edition)
- [2025 Edition](https://github.com/tc39/ecma402/wiki/Finished-Proposals-&-Issues#2025-edition)

### Stage 4 (For 2026 Edition)

| Proposal | Champion | Tests | MDN | SM  | V8  | JSC | Polyfills | Comments |
| -------- | -------- | ----- | --- | --- | --- | --- | --------- | -------- |
| [`Intl Locale Info`][localeinfo]                                              | Frank Tang                   | [:heavy_check_mark:][localeinfo-test262]                        | [:heavy_check_mark:][localeinfo-mdn] | [:heavy_check_mark:][localeinfo-sm] (153) | [:heavy_check_mark:][localeinfo-v8](m99) | [:heavy_check_mark:][localeinfo-jsc] (15.4) | [:heavy_check_mark:](https://formatjs.github.io/docs/polyfills/intl-locale)       |          |
| [`Intl Era and MonthCode Proposal`][era-monthcode] (2027 Edition)| Frank Yung-Fong Tang | [:heavy_check_mark:](https://github.com/tc39/test262/issues/4611) | [:heavy_check_mark:][era-monthcode-mdn] | :heavy_check_mark: (139) | :heavy_check_mark: (m144) | [:white_check_mark:][era-monthcode-jsc] | :x:       | Advanced via Temporal |
| [`Time Zone Canonicalization`](https://github.com/tc39/proposal-canonical-tz) (2027 Edition) | Justin Grant, Richard Gibson | [:heavy_check_mark:](https://github.com/tc39/test262/pull/3837) | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | [:white_check_mark:](https://github.com/formatjs/formatjs/pull/7928) FormatJS (`Intl.DateTimeFormat` integration; unreleased) | Absorbed into Temporal ([TG2 2026-06][canonical-tz-tg2]) |


### Stage 3

| Proposal                                                                      | Champion                     | Tests                                                           | MDN                                  | SM                                  | V8                                       | JSC                                         | Polyfills | Comments |
| ----------------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------- | ------------------------------------ | ----------------------------------- | ---------------------------------------- | ------------------------------------------- | --------- | -------- |
| [Keep trailing zeros][trailing-zeros]                                         | Eemeli Aro                   | [:hourglass:][trailing-zeros-tests]                            | :x:                                  | [:hourglass:][trailing-zeros-sm]    | :x:                                      | :x:                                         | [:white_check_mark:](https://github.com/formatjs/formatjs/pull/7934) FormatJS (unreleased) | Stage 3 at the [2026-05 plenary][trailing-zeros-tc39] |

[localeinfo]: https://github.com/tc39/proposal-intl-locale-info
[localeinfo-mdn]: https://github.com/tc39/ecma402-mdn/issues/21
[localeinfo-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11638
[localeinfo-test262]: https://github.com/tc39/test262/issues/2984
[localeinfo-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1693576
[localeinfo-jsc]: https://bugs.webkit.org/show_bug.cgi?id=227830

### Stage 2.7

_Note: SM, V8, and JSC are not required for Stage 2.7 proposals; however, they may be written as an early proof-of-concept._

| Proposal                                           | Champion             | Tests       | MDN | SM  | V8  | JSC | Polyfills | Comments |
| -------------------------------------------------- | -------------------- | ----------- | --- | --- | --- | --- | --------- | -------- |


[era-monthcode]: https://github.com/tc39/proposal-intl-era-monthcode
[era-monthcode-mdn]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Temporal/PlainDate/era
[era-monthcode-jsc]: https://webkit.org/b/223166
[canonical-tz-tg2]: https://github.com/tc39/ecma402/blob/main/meetings/notes-2026-06-11.md#updates-from-implementers

### Stage 2

_Note: Tests, MDN, SM, V8, and JSC are not required for Stage 2 proposals; however, they may be written as an early proof-of-concept._

| Proposal                                                  | Champion   | Stage 2.7 Reviewers | Spec                                 | Tests | MDN | SM  | V8  | JSC | Comments |
| --------------------------------------------------------- | ---------- | ------------------- | ------------------------------------ | ----- | --- | --- | --- | --- | -------- |
| [`eraDisplay option for Intl.DateTimeFormat`][eradisplay] | Shane Carr | EAO and DLM         | [:hourglass:][eradisplay-spec]       | :x:   | :x: | :x: | :x: | :x: |          |
| [More Currency Display Choices][currency-display]         | Eemeli Aro |                     | [:hourglass:][currency-display-spec] | :x:   | :x: | :x: | :x: | :x: |          |
| [Amount][amount]                                          | Jesse Alama, Eemeli Aro | WH and JHD | [:hourglass:][amount-spec]           | :x:   | :x: | :x: | :x: | :x: | Stage 2 at the [2026-05 plenary][amount-tc39] |
| [Intl Unit Protocol][unit-protocol]                       | Shane F. Carr | RGN, ACE          | [:hourglass:][unit-protocol-spec]    | :x:   | :x: | :x: | :x: | :x: |          |
| [Intl Sequence Units][sequence-units]                     | Shane F. Carr | EAO and DLM       | [:hourglass:][sequence-units-spec]   | :x:   | :x: | :x: | :x: | :x: | Stage 2 at the [2026-05 plenary][sequence-units-tc39] |
| [Stable Formatting][stable-formatting]                    | Eemeli Aro |                     | [:hourglass:][stable-formatting-spec] | :x:  | :x: | :x: | :x: | :x: | Stage 2 at the [2026-05 plenary][stable-formatting-tc39] |

[eradisplay]: https://github.com/tc39/proposal-intl-eradisplay
[eradisplay-spec]: https://github.com/tc39/proposal-intl-eradisplay/blob/main/spec.emu
[currency-display]: https://github.com/tc39/proposal-intl-currency-display-choices
[currency-display-spec]: https://tc39.es/proposal-intl-currency-display-choices/
[unit-protocol]: https://github.com/tc39/proposal-intl-unit-protocol
[unit-protocol-spec]: https://tc39.es/proposal-intl-unit-protocol/
[sequence-units]: https://github.com/tc39/proposal-intl-sequence-units
[sequence-units-spec]: https://tc39.es/proposal-intl-sequence-units/
[sequence-units-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-05/may-20.md#intl-sequence-units-for-stage-1-or-2
[stable-formatting]: https://github.com/tc39/proposal-stable-formatting
[stable-formatting-spec]: https://tc39.es/proposal-stable-formatting/
[stable-formatting-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-05/may-20.md#stable-formatting-for-stage-2
[amount-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-05/may-20.md#amount-for-stage-2
[default-behaviours]: https://github.com/tc39/proposal-intl-default-behaviours
[default-behaviours-spec]: https://tc39.es/proposal-intl-default-behaviours/
[default-behaviours-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-05/may-20.md#default-behaviours-for-some-intl-apis-for-stage-1

### Stage 1

| Proposal                                               | Champion                   | Spec                                                | Comments |
| ------------------------------------------------------ | -------------------------- | --------------------------------------------------- | -------- |
| [Smart Unit Preferences][smartunit]                    | Ben Allen                  | :x:                                                 |          |
| [`Intl.LocaleMatcher`][localematcher]                  | Long Ho                    | :x:                                                 |          |
| [`Intl.Segmenter` v2][segmenter-v2]                    | Frank Yung-fong Tang       | [:heavy_check_mark:][segmenter-v2-spec]             |          |
| [`Intl.MessageFormat`][messageformat]                  | Eemeli Aro & Ujjwal Sharma | [:hourglass:][messageformat-spec]                   |          |
| [Intl Default Behaviours][default-behaviours]          | Eemeli Aro & Henri Sivonen | [:hourglass:][default-behaviours-spec]              | Stage 1 at the [2026-05 plenary][default-behaviours-tc39] |
| [`Intl.MessageFormat.parseResource`][messageresource]  | Eemeli Aro                 | :x:                                                 |          |
| [`Unit Conversion`][unitconversion]                    | Younies Mahmoud            | :x:                                                 |          |
| [`Intl.ZonedDateTimeFormat`][intl.zoneddatetimeformat] | Frank Yung-Fong Tang       | [:heavy_check_mark:][intl.zoneddatetimeformat-spec] |          |
| [Intl.DateTimeFormat Alignment With Other Standards][datetime-alignment] | Eemeli Aro | [:hourglass:][datetime-alignment-spec] | Stage 1 at 2026-07 plenary (notes pending) |
| [Intl Energy Units][energy-units]                      | Johan Røed                 | :x:                                                 | Stage 1 at the [2025-11 plenary][energy-units-tc39]; scope reframed around usages at the [2026-03 plenary][energy-units-tc39-update] |

[messageresource]: https://github.com/tc39/proposal-intl-message-resource
[messageformat]: https://github.com/tc39/proposal-intl-messageformat
[messageformat-spec]: https://tc39.es/proposal-intl-messageformat/
[smartunit]: https://github.com/tc39/proposal-smart-unit-preferences
[localematcher]: https://github.com/tc39/proposal-intl-localematcher
[segmenter-v2]: https://github.com/tc39/proposal-intl-segmenter-v2
[segmenter-v2-spec]: https://tc39.es/proposal-intl-segmenter-v2/
[unitconversion]: https://github.com/younies/unit-conversion-proposal
[intl.zoneddatetimeformat]: https://github.com/tc39/proposal-intl-zoneddatetimeformat
[intl.zoneddatetimeformat-spec]: https://tc39.es/proposal-intl-zoneddatetimeformat/
[amount]: https://github.com/tc39/proposal-amount
[amount-spec]: https://tc39.es/proposal-amount/
[trailing-zeros]: https://github.com/tc39/proposal-intl-keep-trailing-zeros
[trailing-zeros-tests]: https://github.com/tc39/test262/pull/4608
[trailing-zeros-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=2040666
[trailing-zeros-tc39]: https://github.com/tc39/notes/blob/main/meetings/2026-05/may-19.md#intl-keep-trailing-zeros-for-stage-3
[datetime-alignment]: https://github.com/tc39/proposal-intl-datetime-alignment
[datetime-alignment-spec]: https://tc39.es/proposal-intl-datetime-alignment/
[energy-units]: https://github.com/johanrd/proposal-intl-energy-units
[energy-units-tc39]: https://github.com/tc39/notes/blob/main/meetings/2025-11/november-20.md#intl-energy-units-for-stage-1
[energy-units-tc39-update]: https://github.com/tc39/notes/blob/main/meetings/2026-03/march-11.md#intl-energy-units-stage-1-update
