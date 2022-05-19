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

| PR | Title | TC39 | 402 | Tests | MDN | SM | V8 | JSC |
|----|-------|------|-----|-------|-----|----|----|-----|
|#236| [Normative: Support BigInt in NumberFormat and toLocaleString][#236] | [:heavy_check_mark:][#236-tc39] | [:heavy_check_mark:][#236-ecma402] | [:heavy_check_mark:][#236-tests] | [:heavy_check_mark:][#236-mdn] | [:heavy_check_mark:][#236-sm] (70) | [:heavy_check_mark:][#236-v8] (m76) | [:heavy_check_mark:][#236-jsc] (14)
|#349| [Normative: Allow calendar to determine choice of pattern][#349] | [:heavy_check_mark:][#349-tc39] | [:heavy_check_mark:][#349-ecma402] | [:heavy_check_mark:][#349-tests] | [:heavy_minus_sign:][#349-mdn] | [:heavy_check_mark:][#349-sm] | [:heavy_check_mark:][#349-v8] (m80) | [:heavy_check_mark:][#349-jsc]
|#351| [Normative: Permit relatedYear and yearName in output][#351] | [:heavy_check_mark:][#351-tc39] | [:heavy_check_mark:][#351-ecma402] | [:heavy_check_mark:][#351-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/9) | [:heavy_check_mark:][#351-sm] | [:heavy_check_mark:][#349-v8] (m80) | [:heavy_check_mark:][#351-jsc]
|#175| [Normative: Add calendar and numberingSystem options][#175] | [:heavy_check_mark:][#175-tc39] | [:heavy_check_mark:][#175-ecma402] | [:heavy_check_mark:][#175-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/8) | [:heavy_check_mark:][#175-sm] (76) | [:heavy_check_mark:][#175-v8]  (m80) | [:heavy_check_mark:][#175-jsc] (14)
|#430| [Normative: Make @@toStringTag values more meaningful][#430] | [:heavy_check_mark:][#430-tc39] | [:heavy_check_mark:][#430-ecma402] | [:heavy_check_mark:][#430-tests] | [:hourglass:][#430-mdn] | [:heavy_check_mark:][#430-sm] (79) |  [:heavy_check_mark:][#430-v8] (m85) | :heavy_check_mark: (14) |
|#438| [Normative: Update Table 4 Numbering systems][#438] | [:heavy_check_mark:][#438-tc39] | [:heavy_check_mark:][#438-ecma402] | [:heavy_check_mark:][#438-tests] | [:heavy_check_mark:][#438-mdn] | [:heavy_check_mark:][#438-sm] (79) | :heavy_check_mark: | :heavy_check_mark: |
|#444| [Normative: Add length property of RelativeTimeFormat][#444] | [:heavy_check_mark:][#444-tc39] | [:heavy_check_mark:][#444-ecma402] | [:heavy_check_mark:][#444-tests] | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: (14) |
|#487| [Normative: Define @@toStringTag for Intl namespace object][#487] | [:heavy_check_mark:][#487-tc39] | [:heavy_check_mark:][#487-ecma402] | [:heavy_check_mark:][#487-tests] |  [:heavy_check_mark:][#487-mdn] | [:heavy_check_mark:][#487-sm] (83) | [:heavy_check_mark:][#487-v8]  (m86) | :heavy_check_mark: (14) |
|#471| [Normative: handle awkward rounding behavior][#471] | [:heavy_check_mark:][#471-tc39] | [:heavy_check_mark:][#471-ecma402] | [:heavy_check_mark:][#471-tests] | :heavy_minus_sign: | [:heavy_check_mark:][#471-sm] (85) | [:heavy_check_mark:][#471-v8] (m88) | [:heavy_check_mark:][#471-jsc] | |
|#459| [Normative: Allow Collator to get collation from option][#459] | [:heavy_check_mark:][#459-tc39] | [:heavy_check_mark:][#459-ecma402] | [:heavy_check_mark:][#459-tests] | :heavy_check_mark: | [:heavy_check_mark:][#459-sm] (85) | [:heavy_check_mark:][#459-v8] (m86) | [:heavy_check_mark:][#459-jsc] | |
|#347| [Normative: Add fractionalSecondDigits option][#347] | [:heavy_check_mark:][#347-tc39] | [:heavy_check_mark:][#347-ecma402] | [:heavy_check_mark:][#347-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/5) | [:heavy_check_mark:][#347-sm] (84) | [:heavy_check_mark:][#347-v8] (m84) | [:heavy_check_mark:][#347-jsc] (14.1) | |
|#346| [Normative: Add dayPeriod option][#346] | [:heavy_check_mark:][#346-tc39] | [:heavy_check_mark:][#346-ecma402] | [:heavy_check_mark:][#346-tests] | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/6) | [:heavy_check_mark:][#346-sm] (90) | [:heavy_check_mark:][#346-v8] (m92) | [:heavy_check_mark:][#346-jsc] (14.1) |
|#500| [Normative: Use OrdinaryHasInstance in normative optional steps][#500] | [:heavy_check_mark: ][#500-tc39] | [:heavy_check_mark:][#500-ecma402] | [:heavy_check_mark:][#500-tests] | :heavy_minus_sign: | [:heavy_check_mark:][#500-sm] (87) | [:heavy_check_mark:][#500-v8] (m90) | :heavy_check_mark: |
|#429| [Normative: Do not allow duplicate variants within the `tlang` component of a `transformed_extensions`][#429] | [:heavy_check_mark: ][#429-tc39] | [:heavy_check_mark:][#429-ecma402] | [:heavy_check_mark:][#429-tests] | [:heavy_check_mark:][#429-mdn] | [:heavy_check_mark:][#429-sm] (83) | [:heavy_check_mark:][#429-v8] (m89) | [:heavy_check_mark:][#429-jsc] (14.1) |
|#573| [Normative: Fix TimeZoneName issue in FormatDateTimePattern](https://github.com/tc39/ecma402/pull/573) | [:heavy_check_mark:](#573-tc39) | [:heavy_check_mark:](#573-ecma402) | [:x:](#573-tests) | :heavy_minus_sign: | [:x:](#573-sm) | [:x:](#573-v8) | [:x:](#573-jsc) |
|#577| [Normative: Add Lower case mapping definition in 6.1](https://github.com/tc39/ecma402/pull/577) | [:heavy_check_mark:](#577-tg1) | [:heavy_check_mark:](#577-tg2) | [:x:](#577-tests) | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
|#571| [Normative: Add hourCycle to opt before passing to FormatMatcher](https://github.com/tc39/ecma402/pull/571) | [:heavy_check_mark:](#571-tc39) | [:heavy_check_mark:](#571-ecma402) | [:x:](#571-tests) | [:x:](#571-mdn) | [:x:](#571-sm) | [:x:](#571-v8) | [:x:](#571-jsc) |
|#572| [Normative: Fix spec bugs in numberformat.html caused by Unified NumberFormat](https://github.com/tc39/ecma402/pull/572) | [:heavy_check_mark:](#572-tc39) | [:heavy_check_mark:](#572-ecma402) | [:x:](#572-tests) | [:x:](#572-mdn) | [:x:](#572-sm) | [:x:](#572-v8) | [:x:](#572-jsc) |
|#614 | [Normative: Add new numbering system "tnsa"](https://github.com/tc39/ecma402/pull/614) |:x:|:x:|:x:|:x: |:x:|:x:|:x:|:x:|




#### Open PRs

| PR | Title | TC39 | 402 | Tests | MDN | SM | V8 | JSC | Comments |
|----|-------|------|-----|-------|-----|----|----|-----|----------|
|#615| [Normative: Use ListFormat for Array.prototype.toLocaleString #615](https://github.com/tc39/ecma402/pull/615) |:x:|:x:|:x:|:x: |:x:|:x:|:x:|:x:|


[#175]: https://github.com/tc39/ecma402/pull/175
[#175-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
[#175-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-05-09.md#normative-add-calendar-and-numberingsystem-options-175
[#175-tests]: https://github.com/tc39/test262/issues/2331
[#175-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1625975
[#175-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9154
[#175-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209784
[#236]: https://github.com/tc39/ecma402/pull/236
[#236-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-03/mar-27.md#bigint-function-parameter-overloading-and-intlnumberformatprototypeformat
[#236-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-02-21.md
[#236-mdn]: https://bugzilla.mozilla.org/show_bug.cgi?id=1543677#c7
[#236-tests]: https://github.com/tc39/test262/pull/2126
[#236-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1543677
[#236-v8]:  https://chromium-review.googlesource.com/c/v8/v8/+/1575019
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
[#349-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1591664 (Firefox 73)
[#349-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=9155
[#349-jsc]: https://bugs.webkit.org/show_bug.cgi?id=209783
[#351]: https://github.com/tc39/ecma402/pull/351
[#351-tc39]: https://github.com/tc39/notes/blob/master/meetings/2019-10/october-1.md#ecma402-status-updates
[#351-ecma402]: https://github.com/tc39/ecma402/blob/master/meetings/notes-2019-06-13.md#normative-permit-relatedyear-and-yearname-in-output
[#351-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1591664 (Firefox 73)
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
[#500-ecma402]: http://TODO
[#500-tests]: https://github.com/tc39/test262/pull/2949
[#500-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670055
[#500-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10981
[#571]: https://github.com/tc39/ecma402/pull/571
[#571-tc39]: https://github.com/tc39/ecma402/pull/571#issuecomment-850448268
[#571-ecma402]: https://github.com/tc39/ecma402/pull/571#issuecomment-854049058
[#571-tests]: http://TODO
[#571-mdn]: http://TODO
[#571-v8]: http://TODO
[#571-sm]: http://TODO
[#571-jsc]: http://TODO
[#572]: https://github.com/tc39/ecma402/pull/572
[#572-tc39]: https://github.com/tc39/ecma402/pull/572#issuecomment-884719784
[#572-ecma402]: https://github.com/tc39/ecma402/pull/572#issuecomment-854216230
[#572-tests]: http://TODO
[#572-mdn]: http://TODO
[#572-v8]: http://TODO
[#572-sm]: http://TODO
[#572-jsc]: http://TODO
[#573]: https://github.com/tc39/ecma402/pull/573
[#573-tc39]: https://github.com/tc39/ecma402/pull/573#issuecomment-854047479
[#573-ecma402]: https://github.com/tc39/ecma402/pull/573#issuecomment-854047629
[#573-tests]: http://TODO
[#573-mdn]: http://TODO
[#573-v8]: http://TODO
[#573-sm]: http://TODO
[#573-jsc]: http://TODO
[#577-tg1]: https://github.com/tc39/ecma402/pull/577#issuecomment-884652312
[#577-tg2]: https://github.com/tc39/ecma402/pull/577#issuecomment-854216625
[#577-tests]: http://TODO

### Already in 2020 Edition

| Proposal                                                               | Champion                         | Tests | MDN | SM | V8 | JSC | Polyfills | Comments |
| ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
| [`Intl.Relative TimeFormat`][intl.relativetimeformat]                   | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/RelativeTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RelativeTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1270140) ([FF65](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/65#JavaScript)) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7869) (m71) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209770) (14) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-relativetimeformat)|
| [`Intl.Locale`][intl.locale]                                           | Zibi Braniecki, Daniel Ehrenberg | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/Locale) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Locale) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433303) (FF75) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7684) (m74) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209772) (14) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-locale)
| [Intl.NumberFormat Unified API Proposal][numberformat]                 | Shane Carr                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/NumberFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1566410) (~70~ [FF78](https://github.com/tc39/ecma402/issues/200#issuecomment-651960337)) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8515) (m77) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209774) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-unified-numberformat)


### Stage 4 (For 2021 Edition)

| Proposal                                                               | Champion                         | Tests | MDN | SM | V8 | JSC | Polyfills | Comments |
| ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
| [`Intl.ListFormat`][intl.listformat]                                   | Zibi Braniecki                   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/ListFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ListFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1433306) (FF78) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7871) (m72) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209775) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-listformat)| MERGED |
| [`DateTimeFormat` `dateStyle` & `timeStyle`][datetimeformat]           | Zibi Braniecki                   | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1557718) (79) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8702) (m76) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209776)  (14.1) |  [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-datetimeformat) | MERGED |
| [Intl.DisplayNames][proposal-intl-displaynames]                        | Frank Tang                       | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DisplayNames) | [:heavy_check_mark:](https://github.com/tc39/ecma402-mdn/issues/1) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1654116) (FF86) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=8703) (m81) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=209779) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-displaynames) | MERGED |
| [`DateTimeFormat` `formatRange`][formatrange]                 | Felipe Balbontin               | [:heavy_check_mark:](https://github.com/tc39/test262/tree/master/test/intl402/DateTimeFormat) | [:heavy_check_mark:](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) | [:heavy_check_mark:](https://bugzilla.mozilla.org/show_bug.cgi?id=1653024) (91) | [:heavy_check_mark:](https://bugs.chromium.org/p/v8/issues/detail?id=7729) (m76) | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=213822) (14.1) | [:heavy_check_mark:](https://www.npmjs.com/package/@formatjs/intl-datetimeformat) | MERGED |

### Stage 4 (For 2022 Edition)

| Proposal                                                               | Champion                         | Tests | MDN | SM | V8 | JSC | Polyfills | Comments |
| ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
[`Intl.Segmenter`][intl.segmenter] | Richard Gibson | [:heavy_check_mark:][segmenter-tests]  | [:heavy_check_mark:][segmenter-mdn] | [:hourglass:][segmenter-sm] | [:heavy_check_mark:][segmenter-v8] (m87) | [:heavy_check_mark:][segmenter-jsc] (14.1) | :x: | MERGED |
| [`Extend TimeZoneName Option`][extend-timezonename] | Frank Tang  | [:heavy_check_mark:][extend-timezonename-test262]  |:heavy_check_mark: | [:heavy_check_mark:][extend-timezonename-sm] (91) | [:heavy_check_mark:][extend-timezonename-v8](m95)| [:heavy_check_mark:][extend-timezonename-jsc] (15.4) | :x: | MERGED |
| [`Intl.DisplayNames v2`][displaynamesv2] | Frank Tang | [:heavy_check_mark:][displaynamesv2-test262]  |  [:heavy_check_mark:][displaynamesv2-mdn]  | [:heavy_check_mark:][displaynamesv2-sm] (91) | [:heavy_check_mark:][displaynamesv2-v8](m95) | [:heavy_check_mark:][displaynamesv2-jsc] (15.4) | :x: | MERGED |

### Stage 3

| Proposal                                                               | Champion                         | Tests | MDN | SM | V8 | JSC | Polyfills | Comments |
| ---------------------------------------------------------------------- | -------------------------------- | ----- | --- | -- | -- | -- | --------- | -------- |
|[`Intl Locale Info`][localeinfo] | Frank Tang |[:heavy_check_mark:][localeinfo-test262] | [:heavy_check_mark:][localeinfo-mdn]  | [:white_check_mark:][localeinfo-sm] | [:heavy_check_mark:][localeinfo-v8](m99) | [:heavy_check_mark:][localeinfo-jsc] (15.4) | :x: |  |
| [`Intl Enumeration`][intl.enumeration] | Frank Tang |  [:heavy_check_mark:][enum-262] | :heavy_check_mark: | [:heavy_check_mark:][enum-sm] | [:heavy_check_mark:][enum-v8](m99) | [:heavy_check_mark:][enum-jsc] (15.4) | :x: |  |
| [`Intl.NumberFormat V3`][intl.numberfmt.v3] | Shane Carr | [:heavy_check_mark:][nfv3-262] | [:heavy_check_mark:][intl.numberfmt.v3]| [:heavy_check_mark:][nfv3-sm] | [:hourglass:][nfv3-v8] | [:heavy_check_mark:](https://bugs.webkit.org/show_bug.cgi?id=215438) (15.4) |:x:  | |
| [`Intl.DurationFormat`][intl.durationformat] | Ujjwal Sharma, Younies Mahmoud | [:hourglass:][intl.durationformat-test262]  |  [:hourglass:][intl.durationformat-mdn] | [:hourglass:](https://bugzilla.mozilla.org/show_bug.cgi?id=1648139) | [:hourglass:][intl.durationformat-v8] | [:hourglass:](https://bugs.webkit.org/show_bug.cgi?id=214794) |:x:  | |


[intl.listformat]: https://github.com/tc39/proposal-intl-list-format
[intl.relativetimeformat]: https://github.com/tc39/proposal-intl-relative-time
[datetimeformat]: https://github.com/tc39/proposal-intl-datetime-style
[intl.locale]: https://github.com/tc39/proposal-intl-locale
[formatrange]: https://github.com/fabalbon/proposal-intl-DateTimeFormat-formatRange
[numberformat]: https://github.com/tc39/proposal-unified-intl-numberformat
[proposal-intl-displaynames]: https://github.com/tc39/proposal-intl-displaynames
[intl.segmenter]: https://github.com/tc39/proposal-intl-segmenter
[segmenter-tests]: https://github.com/tc39/test262/tree/master/test/intl402/Segmenter
[segmenter-mdn]: https://github.com/tc39/proposal-intl-segmenter/issues/65
[segmenter-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1423593
[segmenter-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=6891
[segmenter-jsc]: https://trac.webkit.org/changeset/266180/webkit
[localeinfo]: https://github.com/tc39/proposal-intl-locale-info
[localeinfo-spec]: https://tc39.es/proposal-intl-locale-info/
[localeinfo-mdn]: https://github.com/tc39/ecma402-mdn/issues/21
[localeinfo-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11638
[localeinfo-test262]: https://github.com/tc39/test262/issues/2984
[localeinfo-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1693576
[localeinfo-jsc]: https://bugs.webkit.org/show_bug.cgi?id=227830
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
[enum-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10743
[enum-jsc]: https://bugs.webkit.org/show_bug.cgi?id=214795
[enum-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1670033
[enum-262]: https://github.com/tc39/test262/issues/3131
[intl.enumeration]: https://github.com/tc39/proposal-intl-enumeration
[intl.enumeration-spec]: https://tc39.es/proposal-intl-enumeration
[nfv3-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=10776
[nfv3-262]: https://github.com/tc39/test262/issues/3132
[nfv3-sm]: https://bugzilla.mozilla.org/show_bug.cgi?id=1648137

### Stage 2

*Note: Tests, MDN, SM, V8, and JSC are not required for Stage 2 proposals; however, they may be written as an early proof-of-concept.*

| Proposal                           | Champion       | Stage 3 Reviewers | Spec | Tests | MDN | SM | V8 | JSC | Comments |
| ---------------------------------- | -------------- | ---------------- | ---- | ----- | --- | -- | -- | --- | -------- |
|  |  || | | |  |  || |


[intl.numberfmt.v3]: https://github.com/tc39/proposal-intl-numberformat-v3
[intl.numberfmt.v3-mdn]: https://github.com/tc39/ecma402-mdn/issues/24
[intl.durationformat-v8]: https://bugs.chromium.org/p/v8/issues/detail?id=11660
[intl.durationformat]: https://github.com/tc39/proposal-intl-duration-format
[intl.durationformat-mdn]: https://github.com/tc39/ecma402-mdn/issues/22
[intl.durationformat-test262]: https://github.com/tc39/test262/issues/3305


### Stage 1

| Proposal                           | Champion       | Spec | Comments |
| ---------------------------------- | -------------- | ---- | -------- |
| [`Smart Unit Preferences`][smartunit] | Younies Mahmoud | :x: |  |
| [`eraDisplay option for Intl.DateTimeFormat`][eradisplay] | Louis-Aime | :x: |  |
| [`Intl.LocaleMatcher`][localematcher] | Long Ho | :x: |  |
| [`Intl.Segmenter v2`][segmenter-v2] | Frank Yung-fong Tang | [:heavy_check_mark:][segmenter-v2-spec] |  |
| [`Intl.MessageFormat`][messageformat] | Eemeli Aro & Dan Minor| :x: |  |
| [`Unit Conversion`][unitconversion] | Younies Mahmoud | :x: |  |

[messageformat]: https://github.com/dminor/proposal-intl-messageformat
[smartunit]: https://github.com/tc39/proposal-smart-unit-preferences
[eradisplay]: https://github.com/tc39/proposal-intl-eradisplay
[localematcher]: https://github.com/tc39/proposal-intl-localematcher
[segmenter-v2]: https://github.com/FrankYFTang/proposal-intl-segmenter-v2
[segmenter-v2-spec]: https://tc39-transfer.github.io/proposal-intl-segmenter-v2
[unitconversion]: https://github.com/younies/unit-conversion-proposal
