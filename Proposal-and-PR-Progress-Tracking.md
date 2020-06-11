diff --git a/Proposal-and-PR-Progress-Tracking.md b/Proposal-and-PR-Progress-Tracking.md
index 63dee41..f485bf8 100644
--- a/Proposal-and-PR-Progress-Tracking.md
+++ b/Proposal-and-PR-Progress-Tracking.md
@@ -27,22 +27,23 @@ Legend:
 |#236| [Normative: Support BigInt in NumberFormat and toLocaleString][#236] | [:heavy_check_mark:][#236-tc39] | [:heavy_check_mark:][#236-ecma402] | [:heavy_check_mark:][#236-tests] | [:heavy_check_mark:][#236-mdn] | [:heavy_check_mark:][#236-sm] (70) | [:heavy_check_mark:][#236-v8] (m76) | [:hourglass:][#236-jsc]
 |#349| [Normative: Allow calendar to determine choice of pattern][#349] | [:heavy_check_mark:][#349-tc39] | [:heavy_check_mark:][#349-ecma402] | [:heavy_check_mark:][#349-tests] | [:heavy_minus_sign:][#349-mdn] | [:heavy_check_mark:][#349-sm] | [:heavy_check_mark:][#349-v8] (m80) | [:hourglass:][#349-jsc]
 |#351| [Normative: Permit relatedYear and yearName in output][#351] | [:heavy_check_mark:][#351-tc39] | [:heavy_check_mark:][#351-ecma402] | [:heavy_check_mark:][#351-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/9) | [:heavy_check_mark:][#351-sm] | [:heavy_check_mark:][#349-v8] (m80) | [:hourglass:][#351-jsc]
-|#175| [Normative: Add calendar and numberingSystem options][#175] | [:heavy_check_mark:][#175-tc39] | [:heavy_check_mark:][#175-ecma402] | [:heavy_check_mark:][#175-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/8) | [:white_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1560355) | [:heavy_check_mark:][#175-v8]  (m80) | [:hourglass:][#175-jsc]
-|#430| [Normative: Make @@toStringTag values more meaningful][#430] | [:heavy_check_mark:][#430-tc39] | [:heavy_check_mark:][#430-ecma402] | :x: | :x: | :x: | :x: | :x: |
+|#175| [Normative: Add calendar and numberingSystem options][#175] | [:heavy_check_mark:][#175-tc39] | [:heavy_check_mark:][#175-ecma402] | [:heavy_check_mark:][#175-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/8) | [:heavy_check_mark:][#175-sm] (76) | [:heavy_check_mark:][#175-v8]  (m80) | [:hourglass:][#175-jsc]
+|#430| [Normative: Make @@toStringTag values more meaningful][#430] | [:heavy_check_mark:][#430-tc39] | [:heavy_check_mark:][#430-ecma402] | :x: | :x: | [:heavy_check_mark:][#430-sm] (79) | :x: | :x: |
 |#438| [Normative: Update Table 4 Numbering systems][#438] | [:heavy_check_mark:][#438-tc39] | [:heavy_check_mark:][#438-ecma402] | :x: | :x: | :x: | :x: | :x: |
-|#444| [Normative: Add length property of RelativeTimeFormat][#444] | [:heavy_check_mark:][#444-tc39] | [:x:][#444-ecma402] | :x: | :x: | :x: | :x: | :x: |
+|#444| [Normative: Add length property of RelativeTimeFormat][#444] | [:heavy_check_mark:][#444-tc39] | [:x:][#444-ecma402] | :x: | :x: | [:hourglass:][#444-sm] | :x: | :x: |
 
 #### Open PRs
 
 | PR | Title | TC39 | 402 | Tests | MDN | SM | V8 | JSC | Comments |
 |----|-------|------|-----|-------|-----|----|----|-----|----------|
-|#346| [Normative: Add dayPeriod option][#346] | [:heavy_check_mark:][#346-tc39] | [:heavy_check_mark:][#346-ecma402] | [:heavy_check_mark:][#346-tests] | [:hourglass:](https://github.com/tc39/ecma402-mdn/issues/6) | [:hourglass:][#346-sm] | [:hourglass:][#346-v8] | :x: |
-|#347| [Normative: Add fractionalSecondDigits option][#347] | [:heavy_check_mark:][#347-tc39] | [:heavy_check_mark:][#347-ecma402] | [:hourglass:][#347-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/5) | [:white_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1568134) | [:hourglass:][#347-v8] | :x: |
+|#346| [Normative: Add dayPeriod option][#346] | [:heavy_check_mark:][#346-tc39] | [:heavy_check_mark:][#346-ecma402] | [:heavy_check_mark:][#346-tests] | [:hourglass:](https://github.com/tc39/ecma402-mdn/issues/6) | [:white_check_mark:][#346-sm] | [:hourglass:][#346-v8] | :x: |
+|#347| [Normative: Add fractionalSecondDigits option][#347] | [:heavy_check_mark:][#347-tc39] | [:heavy_check_mark:][#347-ecma402] | [:hourglass:][#347-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/5) | [:white_check_mark:][#347-sm] | [:hourglass:][#347-v8] | :x: |
 
 [#175]: https://github.com/tc39/ecma402/pull/175
 [#175-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
 [#175-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-05-09.md#normative-add-calendar-and-numberingsystem-options-175
 [#175-tests]: https://github.com/tc39/test262/issues/2331
+[#175-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1625975
 [#175-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9154
 [#175-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209784
 [#236]: https://github.com/tc39/ecma402/pull/236
@@ -57,12 +58,12 @@ Legend:
 [#346-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
 [#346-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-add-dayperiod-option
 [#346-tests]: https://github.com/tc39/test262/issues/2357
-[#346-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1569103
+[#346-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645115
 [#346-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9283
 [#347]: https://github.com/tc39/ecma402/pull/347
 [#347-tc39]: https://github.com/tc39/tc39-notes/blob/master/meetings/2019-06/june-4.md#8ii-ecma-402-internationalization-status-updates
 [#347-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-07-11.md#normative-add-fractionalseconddigits-option
-[#347-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1568134
+[#347-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645107
 [#347-tests]: https://github.com/tc39/test262/issues/2356
 [#347-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9284
 [#349]: https://github.com/tc39/ecma402/pull/349
@@ -83,12 +84,14 @@ Legend:
 [#430]: https://github.com/tc39/ecma402/pull/430
 [#430-tc39]: http://todo
 [#430-ecma402]: http://todo
+[#430-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1642962
 [#438]: https://github.com/tc39/ecma402/pull/438
 [#438-tc39]: http://todo
 [#438-ecma402]: http://todo
 [#444]: https://github.com/tc39/ecma402/pull/444
 [#444-tc39]: http://todo
 [#444-ecma402]: http://todo
+[#444-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1645118
 
 ### Stage 4
 
@@ -96,14 +99,14 @@ Legend:
 | ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
 | [`Intl.Relative TimeFormat`][intl.relativetimeformat]                   | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/RelativeTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RelativeTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1270140) ([FF65](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/65#JavaScript)) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7869) (m71) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209770) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-relativetimeformat)|
 | [`Intl.Locale`][intl.locale]                                           | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/Locale) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Locale) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433303) (FF75) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7684) (m74) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209772) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-locale)
-| [Intl.NumberFormat Unified API Proposal][numberformat]                 | Shane Carr                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/NumberFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) | [:white_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1566410) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8515) (m77) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209774) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-unified-numberformat)
+| [Intl.NumberFormat Unified API Proposal][numberformat]                 | Shane Carr                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/NumberFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1566410) (70) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8515) (m77) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209774) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-unified-numberformat)
 
 ### Stage 3
 
 | Proposal                                                               | Champion                         | Tests | MDN | SM | V8 | JSC | Polyfills | Comments |
 | ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
 | [`Intl.ListFormat`][intl.listformat]                                   | Zibi Braniecki                   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/ListFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ListFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433306) (FF78) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7871) (m72) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209775) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-listformat)
-| [`DateTimeFormat` `dateStyle` & `timeStyle`][datetimeformat]           | Zibi Braniecki                   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:hourglass:](https://bugzilla.mozilla.org/show_bug.cgi?id=1557718) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8702) (m76) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209776) |
+| [`DateTimeFormat` `dateStyle` & `timeStyle`][datetimeformat]           | Zibi Braniecki                   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1557718) (79) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8702) (m76) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209776) |
 | [`DateTimeFormat` `formatRange`][formatrange]                 | Felipe Balbontin               | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:hourglass:](https://bugzilla.mozilla.org/show_bug.cgi?id=1496584) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7729) (m76) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209778) | | Blocked by [ICU-20707](https://unicode-org.atlassian.net/browse/ICU-20707), [ICU-20710](https://unicode-org.atlassian.net/browse/ICU-20710) |
 | [Intl.DisplayNames][proposal-intl-displaynames]                        | Frank Tang                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DisplayNames) | [:hourglass:](https://github.com/tc39/ecma402-mdn/issues/1) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1557727) (FF78) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8703) (m81) | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=209779) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-displaynames)
 
@@ -127,4 +130,4 @@ Legend:
 
 | Proposal                           | Champion       | Spec | Comments |
 | ---------------------------------- | -------------- | ---- | -------- |
-| [`Intl.DurationFormat`](https://github.com/younies/proposal-intl-duration-format) | Younies Mahmoud | :x: |  |
\ No newline at end of file
+| [`Intl.DurationFormat`](https://github.com/younies/proposal-intl-duration-format) | Younies Mahmoud | :x: |  |
