# Finished Proposals

## 2020 Edition

| Proposal                                               | Champion                         | Tests                                                                                       | MDN                                                                                                                       | SM                                                                                                                                                                   | V8                                                                               | JSC                                                                         | Polyfills                                                                               | Comments |
| ------------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------- |
| [`Intl.Relative TimeFormat`][intl.relativetimeformat]  | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:]()                                                                      | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RelativeTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1270140) ([FF65](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/65#JavaScript)) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7869) (m71) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209770) (14)   | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-relativetimeformat)   |
| [`Intl.Locale`][intl.locale]                           | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/Locale)       | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Locale)             | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433303) (FF75)                                                                                    | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7684) (m74) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209772) (14)   | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-locale)               |
| [Intl.NumberFormat Unified API Proposal][numberformat] | Shane Carr                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/NumberFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat)       | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1566410) (~70~ [FF78](https://github.com/tc39/ecma402/issues/200#issuecomment-651960337))          | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8515) (m77) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209774) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-unified-numberformat) |

[intl.relativetimeformat]: https://github.com/tc39/proposal-intl-relative-time
[intl.locale]: https://github.com/tc39/proposal-intl-locale
[numberformat]: https://github.com/tc39/proposal-unified-intl-numberformat

## 2021 Edition

| Proposal                                                     | Champion         | Tests                                                                                         | MDN                                                                                                                   | SM                                                                                | V8                                                                               | JSC                                                                         | Polyfills                                                                         | Comments |
| ------------------------------------------------------------ | ---------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------- |
| [`Intl.ListFormat`][intl.listformat]                         | Zibi Braniecki   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/ListFormat)     | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ListFormat)     | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433306) (FF78) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7871) (m72) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209775) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-listformat)     | MERGED   |
| [`DateTimeFormat` `dateStyle` & `timeStyle`][datetimeformat] | Zibi Braniecki   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1557718) (79)   | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8702) (m76) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209776) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-datetimeformat) | MERGED   |
| [Intl.DisplayNames][proposal-intl-displaynames]              | Frank Tang       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DisplayNames)   | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/1)                                                    | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1654116) (FF86) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8703) (m81) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209779) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-displaynames)   | MERGED   |
| [`DateTimeFormat` `formatRange`][formatrange]                | Felipe Balbontin | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1653024) (91)   | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7729) (m76) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=213822) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-datetimeformat) | MERGED   |

[intl.listformat]: https://github.com/tc39/proposal-intl-list-format
[datetimeformat]: https://github.com/tc39/proposal-intl-datetime-style
[formatrange]: https://github.com/fabalbon/proposal-intl-DateTimeFormat-formatRange
[proposal-intl-displaynames]: https://github.com/tc39/proposal-intl-displaynames

## 2022 Edition

| Proposal                                            | Champion       | Tests                                             | MDN                                      | SM                                                | V8                                                 | JSC                                                  | Polyfills | Comments |
| --------------------------------------------------- | -------------- | ------------------------------------------------- | ---------------------------------------- | ------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------- | --------- | -------- |
| [`Intl.Segmenter`][intl.segmenter]                  | Richard Gibson | [:heavy_check_mark:][segmenter-tests]             | [:heavy_check_mark:][segmenter-mdn]      | [:heavy_check_mark:][segmenter-sm] (125)          | [:heavy_check_mark:][segmenter-v8] (m87)           | [:heavy_check_mark:][segmenter-jsc] (14.1)           | :x:       | MERGED   |
| [`Extend TimeZoneName Option`][extend-timezonename] | Frank Tang     | [:heavy_check_mark:][extend-timezonename-test262] | :heavy_check_mark:                       | [:heavy_check_mark:][extend-timezonename-sm] (91) | [:heavy_check_mark:][extend-timezonename-v8] (m95) | [:heavy_check_mark:][extend-timezonename-jsc] (15.4) | :x:       | MERGED   |
| [`Intl.DisplayNames v2`][displaynamesv2]            | Frank Tang     | [:heavy_check_mark:][displaynamesv2-test262]      | [:heavy_check_mark:][displaynamesv2-mdn] | [:heavy_check_mark:][displaynamesv2-sm] (91)      | [:heavy_check_mark:][displaynamesv2-v8] (m95)      | [:heavy_check_mark:][displaynamesv2-jsc] (15.4)      | :x:       | MERGED   |

[intl.segmenter]: https://github.com/tc39/proposal-intl-segmenter
[segmenter-tests]: https://github.com/tc39/test262/tree/master/test/intl402/Segmenter
[segmenter-mdn]: https://github.com/tc39/proposal-intl-segmenter/issues/65
[segmenter-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1423593
[segmenter-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=6891
[segmenter-jsc]: https://trac.webkit.org/changeset/266180/webkit
[extend-timezonename]: https://github.com/tc39/proposal-intl-extend-timezonename
[extend-timezonename-spec]: https://tc39.es/proposal-intl-extend-timezonename/
[extend-timezonename-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11661
[extend-timezonename-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1710429
[extend-timezonename-jsc]: https://bugs.webkit.org/show_bug.cgi?id=227831
[extend-timezonename-test262]: https://github.com/tc39/test262/issues/2996
[displaynamesv2-spec]: https://tc39.es/intl-displaynames-v2/
[displaynamesv2]: https://github.com/tc39/intl-displaynames-v2
[displaynamesv2-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11637
[displaynamesv2-test262]: https://github.com/tc39/test262/issues/2997
[displaynamesv2-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1693575
[displaynamesv2-jsc]: https://bugs.webkit.org/show_bug.cgi?id=227832
[displaynamesv2-mdn]: https://github.com/tc39/ecma402-mdn/issues/23

# 2023 Edition

| Proposal                                    | Champion   | Tests                          | MDN                                         | SM                                  | V8                                   | JSC                                                                         | Polyfills                                                                                     | Comments |
| ------------------------------------------- | ---------- | ------------------------------ | ------------------------------------------- | ----------------------------------- | ------------------------------------ | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------- |
| [`Intl Enumeration`][intl.enumeration]      | Frank Tang | [:heavy_check_mark:][enum-262] | [:heavy_check_mark:][enum-mdn]              | [:heavy_check_mark:][enum-sm] (93)  | [:heavy_check_mark:][enum-v8](m99)   | [:heavy_check_mark:][enum-jsc] (15.4)                                       | [:heavy_check_mark:](https://github.com/formatjs/formatjs/tree/main/packages/intl-enumerator) |          |
| [`Intl.NumberFormat V3`][intl.numberfmt.v3] | Shane Carr | [:heavy_check_mark:][nfv3-262] | [:heavy_check_mark:][intl.numberfmt.v3-mdn] | [:heavy_check_mark:][nfv3-sm] (116) | [:heavy_check_mark:][nfv3-v8] (m106) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=215438) (15.4) | :heavy_check_mark:                                                                            |          |

[enum-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10743
[enum-jsc]: https://bugs.webkit.org/show_bug.cgi?id=214795
[enum-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670033
[enum-262]: https://github.com/tc39/test262/issues/3131
[intl.enumeration]: https://github.com/tc39/proposal-intl-enumeration
[enum-mdn]: https://github.com/mdn/content/issues/8618
[nfv3-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10776
[nfv3-262]: https://github.com/tc39/test262/issues/3132
[nfv3-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1648137
[intl.numberfmt.v3]: https://github.com/tc39/proposal-intl-numberformat-v3
[intl.numberfmt.v3-mdn]: https://github.com/tc39/ecma402-mdn/issues/24

# 2025 Edition

| Proposal                                     | Champion                       | Tests                                             | MDN                                           | SM                                                 | V8                                                  | JSC                                                  | Polyfills                                          | Comments |
| -------------------------------------------- | ------------------------------ | ------------------------------------------------- | --------------------------------------------- | -------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------- | -------- |
| [`Intl.DurationFormat`][intl.durationformat] | Ujjwal Sharma, Younies Mahmoud | [:heavy_check_mark:][intl.durationformat-test262] | [:heavy_check_mark:][intl.durationformat-mdn] | [:heavy_check_mark:][intl.durationformat-sm] (136) | [:heavy_check_mark:][intl.durationformat-v8] (m129) | [:heavy_check_mark:][intl.durationformat-jsc] (16.4) | [:heavy_check_mark:][intl.durationformat-polyfill] |          |

[intl.durationformat]: https://github.com/tc39/proposal-intl-duration-format
[intl.durationformat-mdn]: https://github.com/tc39/ecma402-mdn/issues/22
[intl.durationformat-test262]: https://github.com/tc39/test262/issues/3305
[intl.durationformat-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1648139
[intl.durationformat-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11660
[intl.durationformat-jsc]: https://bugs.webkit.org/show_bug.cgi?id=214794
[intl.durationformat-polyfill]: https://formatjs.io/docs/polyfills/intl-durationformat
