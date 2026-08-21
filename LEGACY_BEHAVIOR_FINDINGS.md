# 「バグに見えるが、既存挙動として業務が依存している可能性のある箇所」

調査対象: 歴史的 Mifos コードベース（金融計算・返済スケジュール・日付・コレクションシート・インポートを中心）。
テストコードのみの握りつぶしは除外。確信度の高い順。

凡例:
- **確信度**: コード・コメント・テストから読み取れる確からしさ
- **仕様寄り / 欠陥寄り**: 刷新時の初期仮説。最終判断は業務確認後。

---

## 1. 日次金利が設定値を無視して常に 365 日年で割る

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/clientportfolio/newloan/domain/DecliningBalanceWithInterestCalculatedDailyFormula.java` 26行付近  
   利用側: `DecliningBalanceWithInterestCalculatedDailyLoanInterestCalculator` / `FlatWithInterestCalculatedDailyLoanInterestCalculator`

2. **何がおかしいか**  
   APR を `365.0` のリテラルで割っている。一方 `AccountingRules.getNumberOfInterestDays()` は設定ファイルから **360 または 365** のみ許可する。貯蓄金利 (`SimpleInterestCalculationStrategy`) や週次ローン期間計算は設定値を使う。日次ローン金利だけ設定と断絶している。

3. **仕様である可能性**  
   「利息を日割りする商品」は実際の暦日（うるう年含む 365/366）で日利を出し、会計年 360 日は月次フラット/ディクライニング専用、という運用。360 日設定の MFI でも日次商品だけ実日数ベースで計算してきた可能性がある。

4. **刷新時の扱い**  
   **現行踏襲を既定とし、変更前に確認必須。**  
   確認先: ローン商品担当 / 会計ルール設定者。  
   確認内容: `AccountingRules.NumberOfInterestDays=360` の環境で「Interest calculated daily」商品の既存スケジュール・延滞利息が 365 ベースであることを知っているか。360 に揃えると既存残高・利息が変わる。

**確信度: 高**（ハードコード vs 設定の対比が明確） / **仕様寄り**

---

## 2. 月次ローンの会計年数は常に「1ヶ月=30日 / 年=360日」

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/clientportfolio/newloan/domain/LoanDurationInAccountingYearsCalculatorFactoryForMonthlyRecurrence.java` 29–38行  
   `LoanDecliningInterestAnnualPeriodCalculatorForMonthlyRecurrence.java` 28–34行

2. **何がおかしいか**  
   - 期間: `daysInMonth = 30` 固定。引数 `interestDays` は未使用。コメントに「なぜ 360 なのか keithw に聞け」と TODO。  
   - ディクライニング月次の期間数: `12 / recurEvery` のみ。FIXME が「360（均等30日）と 365 を区別していない。すべきか？」と明記。  
   週次版 (`LoanDurationInAccountingYearsCalculatorFactoryForWeeklyRecurrence`) は `interestDays` を正しく使う。**コピペ対になる週次実装だけ一般的仕様に近い。**

3. **仕様である可能性**  
   マイクロファイナンスでよくある 30/360（US 30/360 に近い均等月）フラット金利。カレンダー月（28–31日）やうるう年を無視した利息は、既存の返済表・領収書・報告書の数字そのもの。

4. **刷新時の扱い**  
   **フラット/ディクライニング月次は現行踏襲が安全。** 365 日年や実暦月に変えると全月次商品の利息・元本内訳が変わる。  
   確認先: 商品定義と会計。週次・日次と月次で「利息日数」設定の効き方が違うことを現場が認識しているか。

**確信度: 高**（実装者自身が FIXME/TODO で意図不明と記録） / **仕様寄り（月次 30/360）**

---

## 3. 端数調整を「最終回」ではなく「初回（猶予後最初）」に載せるオプション

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/clientportfolio/newloan/domain/FirstInstallmentRoudingDifferenceLoanScheduleRounder.java` 24–84行  
   切替: `LoanBO.java` 1164–1168行（`isRoundingDifferenceInFirstPayment()`）  
   既定の説明: `DefaultLoanScheduleRounder.java` 45–100行（最終回で吸収、と文書化）

2. **何がおかしいか**  
   基底クラスの javadoc は「累積丸め差は最終回」と書く。フラット金利かつ商品フラグ ON のとき、猶予期間の直後の回に `roundAndAdjustLastInstallment_v2` を呼ぶ（名前は Last だが初回非猶予回）。クラス名の typo（Rouding）も残っている。

3. **仕様である可能性**  
   最終回が膨らむのを嫌う MFI 向けの明示フラグ。初回で調整した方が「毎回ほぼ同額」に見える、という現場要望。商品マスタの項目として生き残っている以上、ON の商品がある前提で扱うべき。

4. **刷新時の扱い**  
   **フラグの意味は現行踏襲。** フラット以外は `super.round` に落ちる点も確認すること（ディクライニングではフラグ無効）。  
   確認先: ローン商品定義の「rounding difference in first payment」を使っている機関があるか。

**確信度: 高** / **仕様（商品オプション）**

---

## 4. 「支払済」判定の許容誤差が最小単位の半分ではない（2小数なら 0.009）

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/framework/util/helpers/Money.java` 359–361行  
   利用: `LoanScheduleEntity.recordPayment` 725–727行、`LoanBO.paymentAmountIsValid` / `getLoanPaymentType` 3073–3087行

2. **何がおかしいか**  
   ```
   delta = 9 * 10^(-(digitsAfterDecimal + 1))
   ```
   小数2桁なら **0.009**。一般的な「最小通貨単位の半分（0.005）」や「1単位（0.01）」ではない。`double` と `Math.pow` 使用。  
   `MoneyTest.testDetermineWhetherTinyAmount` が 0.005 を tiny、0.05 を非 tiny と固定している。

3. **仕様である可能性**  
   丸め誤差で数 mill 残ったローンを完済扱いにするためのバンド。0.01 未満でも 0.009 超は未完済のまま残る。過払い許可なしの入金チェックも同じ閾値に依存。

4. **刷新時の扱い**  
   **現行踏襲を強く推奨。** 変えると「完済したつもりが未完済」「わずかな残が新しい期日に載る」が起きる。  
   確認先: 回収・会計。残 0.01 未満をどうクローズしているか。

**確信度: 高**（テストが仕様化） / **仕様**

---

## 5. 最終回丸めのデフォルトが CEILING（常に切り上げ）

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/config/AccountingRules.java` 43–45, 355–358行  
   適用: `DefaultLoanScheduleRounderHelper`（final rounding）

2. **何がおかしいか**  
   初期丸め・通貨丸めのデフォルトは HALF_UP。最終回だけ CEILING。銀行の「四捨五入」や「銀行家丸め」ではない。未設定 MFI は総返済額が数式上の正確値より大きくなりうる。

3. **仕様である可能性**  
   回収不足を避けるための機関方針。設定画面で変更可能なので、本番は CEILING / FLOOR / HALF_UP が混在しうる。受け入れテストも複数モードを明示的に切り替えている。

4. **刷新時の扱い**  
   **設定値を現行踏襲。デフォルト CEILING を「バグなので HALF_UP に」と変えない。**  
   確認先: 現行 `FinalRoundingMode` / `InitialRoundingMode` / `CurrencyRoundingMode` の本番値。

**確信度: 高** / **仕様（設定デフォルト）**

---

## 6. 日付ロケール引数を破棄して常に Locale.UK（日/月/年）

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/framework/util/helpers/DateUtils.java`  
   - `internalLocale = Locale.UK`（60, 64行）  
   - `getUserLocaleDate` 113–116, 121–124行  
   - `getDBtoUserFormatString` / `Short` 462–475行  
   コメント: 「1.1 リリース用。日付がローカライズされたら削除」

2. **何がおかしいか**  
   メソッドは `Locale` を受け取るが、直後に UK で上書き。US ロケールのユーザーでも画面・監査ログは D/M/Y。コメントは「暫定」だが 1.1 以降も残存。  
   さらに `getDateAsSentFromBrowser` は `value == ""`（参照比較）。テストが **インターン済み `""` は null、`new String("")` は InvalidDateException** と仕様化している（`DateUtilsTest` 190–197行）。

3. **仕様である可能性**  
   画面の日付入力は英 UK 形式で統一、という 1.1 の凍結。空文字の intern 有無で null / 例外が分かれる挙動に、Struts の空フィールド処理が乗っている可能性。  
   `testIsValidDate` は `2/13/2000` を無効（月が13）としており、M/D/Y を意図的に拒否。

4. **刷新時の扱い**  
   **表示・入力フォーマットは現行踏襲（UK）が安全。** ユーザーロケール追従にすると既存データの解釈が月日逆転する。  
   `== ""` は欠陥に見えるが、**変更すると空日付のバリデーションが変わる。** 確認先: UI / 多言語展開担当。米国形式を使っている拠点があるか。

**確信度: 高**（コメント＋テスト） / **仕様（UK 固定）。空文字比較は欠陥寄りだがテスト済み**

---

## 7. ローンサイクル未該当時に「最後のレンジ」へフォールバック（空 catch 付き）

1. **ファイルと行番号**  
   `LoanOfferingBO.java`  
   - 金額: 1001–1018行、最終ローン額: 1026–1043行  
   - 回数: 1080–1092, 1106–1118行  
   `ClientPerformanceHistoryEntity.java` 145–159, 220–233行（同様の空 catch）  
   `GroupPerformanceHistoryEntity` にも同型

2. **何がおかしいか**  
   `CollectionUtils.find` は見つからなければ **null を返すだけで投げない**。空の `catch (Exception e) {}` はほぼデッドだが、Predicate 内 NPE 等を握りつぶす。  
   見つからない場合は `last(getLoanAmountFromLoanCycle())`。コレクションは **HashSet** なので `last()` は「最大サイクル」ではなくイテレータの末尾（順序不定）。  
   レンジは `rangeIndex` の完全一致（0〜5）。UI は6行固定。サイクル 6 以上はどの行にも一致せずフォールバックする。

3. **仕様である可能性**  
   画面上の最終行を「N 回目以降」のオープンレンジとして使う運用。実装は `>= 5` ではなく「一致しなければ last()」。Hibernate の読み順によっては最終行以外が選ばれ、**同じ顧客でも起動ごとに違う上限額**になりうる。現場が「5回目以降は最終行の限度額」と説明しているなら、意図は仕様・実装は不完全。

4. **刷新時の扱い**  
   **「未該当は最高レンジ」という業務ルールの有無を先に確認。** あるなら `rangeIndex` 最大、または最終行を `5+` として明示実装。空 catch はログ付きの null 扱いにしてよい。  
   確認先: 商品定義（By loan cycle の6行目の意味）、与信。サイクル 6 以上の顧客の現行限度額。

**確信度: 高（フォールバックの存在） / 中（HashSet の last が本番で安定しているか）** / **仕様寄り（オープン最終バケット）＋実装欠陥**

---

## 8. インポート取消しが失敗しても「取消済み」になる

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/application/importexport/servicefacade/ImportTransactionsServiceFacadeWebTier.java` 216–234行

2. **何がおかしいか**  
   - 調整済み支払いは `BusinessRuleException` を握りつぶしスキップ（コメント `//nothing to do`）。  
   - 取消本体の `MifosRuntimeException` も握りつぶし（`TODO: validation will be added with MIFOS-5779`）。  
   その後ファイルを phased out として保存。UI は取消成功に見えるが、一部取引は残る。

3. **仕様である可能性**  
   「後から手修正した口座は取り消さない。残りは戻す」という部分取消。MIFOS-5779 未完了なので、**意図した部分取消というより未完成**の可能性が高い。ただし本番で「取消したのに残る入金」を手作業で片付けているなら、その運用が現行仕様。

4. **刷新時の扱い**  
   **黙って成功にしない方がよいが、部分取消を業務が使っているなら踏襲＋明示。**  
   確認先: インポート運用（MPESA/銀行ファイル）。取消後に残取引があることを既知としているか。既知なら「取消不可の口座をリストする」が刷新案。

**確信度: 高** / **欠陥寄り（TODO 残）。部分取消としては仕様になりうる**

---

## 9. 変動分割の丸めが `Math.round(double)` で整数通貨単位

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/clientportfolio/newloan/domain/VariableInstallmentLoanScheduleRounder.java` 19–45行

2. **何がおかしいか**  
   BigDecimal 除算のあと `doubleValue()` → `Math.round` → `long`。小数通貨（パイサ等）を捨てて整数に揃える。`AccountingRules` の丸めモードは未使用。コメントは「最終回以外の合計を丸める」だが、実装は元本の付け替えのみ（利息・手数料はそのまま）。最終回元本は `loanAmount - 累計`。

3. **仕様である可能性**  
   変動分割は「毎回きりの良い金額（例: 1000 ルピー）」で回収し、端数は最終回、という現金現場向け。小数第2位の HALF_UP より粗い。

4. **刷新時の扱い**  
   **変動分割商品の現行表をサンプルで比較してから。** 整数化をやめると毎回の請求額が変わる。  
   確認先: 変動分割を使っている商品。端数を最終回に寄せているか。

**確信度: 高** / **仕様寄り（粗い現金単位）**

---

## 10. コレクションシート上の貯蓄を常に MANDATORY（type=1）扱い

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/application/servicefacade/CollectionSheetDtoTranslatorImpl.java` 163行, 192–193行  
   判定: `CollectionSheetEntryDto.java` 318–337行  
   DTO: `CollectionSheetCustomerSavingDto` に貯蓄タイプ項目なし

2. **何がおかしいか**  
   グループ貯蓄・個人貯蓄とも `savingsTypeId = Short.valueOf("1")`（`SavingsType.MANDATORY`）。個人側は `recommendedAmntUnitId` も `"1"` 固定。任意貯蓄なら未払い回を1件だけ載せる分岐があるが、常に必須扱いになり複数回分が載りうる。DTO にタイプが無いため、クエリ側で落としている。

3. **仕様である可能性**  
   コレクションシートは必須貯蓄の回収専用、任意は別画面、という運用。その場合ハードコードは「バグ」ではなくスコープ。任意貯蓄をシートで集めてきた機関では、表示件数・督促額が必須ロジックになっている。

4. **刷新時の扱い**  
   **任意貯蓄をシートに載せる業務があるか確認。** 無いなら現行踏襲でよい。あるなら DTO にタイプを流す。  
   確認先: 回収担当。任意貯蓄商品のコレクションシート利用有無。

**確信度: 高（ハードコード） / 中（業務が任意をシートに載せているか不明）** / **仕様にも欠陥にもなりうる**

---

## 11. 顧客口座の免除は WaiveEnum を無視して手数料+罰金をまとめて免除

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/customers/business/CustomerAccountBO.java` 461–479行  
   ローン側は `LoanBO.waiveFeeAmountDue` / `waivePenaltyAmountDue` で種別分岐  
   `CustomerScheduleEntity.waiveFeeCharges()` は本番から未使用

2. **何がおかしいか**  
   `waiveAmountOverDue(WaiveEnum chargeType)` の引数は `@SuppressWarnings("unused")`。常に `waiveCharges()`（misc fee + penalty）。ローン口座は FEES / PENALTY を分けられる。顧客（センター/グループ）口座だけまとめ打ち。`waiveFeeCharges()` はローンからのコピペ残骸。

3. **仕様である可能性**  
   顧客口座のチャージは少額で、現場は「延滞チャージ一括免除」しか使わない。ローンのような部分免除 UI が顧客口座に無いなら仕様。

4. **刷新時の扱い**  
   **顧客口座に手数料のみ/罰金のみ免除の画面・権限があるか確認。** 無ければ現行（一括）踏襲。あるのに一括なら欠陥。  
   確認先: センター/グループのチャージ免除オペレーション。

**確信度: 高** / **仕様寄り（顧客口座は一括）**

---

## 12. 手数料免除は明細を clear、罰金免除は明細を残す

1. **ファイルと行番号**  
   `LoanScheduleEntity.java`  
   - `waiveFeeCharges` 332–340行（`getAccountFeesActionDetails().clear()`）  
   - `waivePenaltyCharges` 446–454行（clear なし、金額ゼロ化）  
   活動ログ: 手数料「期限到来」は `FEE_WAIVED`、延滞手数料は `AMOUNT + 金額 + WAIVED`（`LoanBO` 1611–1663行）— 罰金延滞と同じ書式で手数料期限到来だけ違う。

2. **何がおかしいか**  
   同じ「免除」なのに永続化後の形が違う。手数料はスケジュールから消える。罰金行は残る。監査・再計算・レポートの集計キーがずれる。活動メッセージのコピペ不揃い。

3. **仕様である可能性**  
   手数料は「最初から無かった」ことにし、罰金は規制上免除記録を残す。あるいは手数料 clear は Hibernate 親子削除のための実装都合で、業務差ではない。

4. **刷新時の扱い**  
   **帳票が免除後の fee 行 / penalty 行の有無に依存していないか確認。** メッセージ文言の不揃いは表示だけなら修正してよい。  
   確認先: 会計・監査、ローン活動履歴の利用者。

**確信度: 中〜高** / **非対称は仕様の可能性。活動文字列は欠陥寄り**

---

## 13. 調整不可のマジック: installmentId=0 および「実行時利息控除の第1回」

1. **ファイルと行番号**  
   `LoanBO.java` 849–851, 3130行  
   `LoanTrxnDetailEntity.java` 288行  
   クローズ時支払種別: `getPaymentTypeEntity(Short.valueOf("1"))`（現金）1524, 1556, 3779行  
   最終調整対象の上書き: `getLastPmntToBeAdjusted` 1576–1598行（MIFOS-5694 / MIFOS-4238）

2. **何がおかしいか**  
   - installment `0` は実行（disbursal）相当で調整禁止。  
   - 実行時利息控除ローンの第1回も調整禁止。  
   - 単独ローンは支払リストの **最後（実行）をスキップ**してから非ゼロを探す。グループ親だけ基底実装。コメントは MIFOS-5692 修正までの workaround。  
   償却/リスケは常に支払種別 1（Cash）。

3. **仕様である可能性**  
   実行と利息前取りを「通常入金」として取り消すと元本・GL が壊れる。現場は調整メニューがグレーになることを知っている。償却を現金以外で記帳する運用は無かった前提。

4. **刷新時の扱い**  
   **調整可否ルールは現行踏襲。** 支払種別 1 は enum 化してよいが値は変えない。MIFOS-5694 のグループメンバ調整不可は「2.4 以前データ」依存なので、残存データ有無を確認。  
   確認先: ローン調整・実行取消のオペレーション、GLIM。

**確信度: 高** / **仕様（JIRA ワークアラウンド含む）**

---

## 14. 延滞日数のデフォルトが 10 / 30 で internally 矛盾

1. **ファイルと行番号**  
   `LoanPrdPersistence.retrieveLatenessForPrd` 47–73行 → クエリ空なら **`Short.valueOf("10")`**  
   `ConfigConstants.LATENESS_DAYS_DEFAULT` = **30**  
   シード: `prd_type.lateness_days="10"`  
   利用: `LoanBO.getDaysWithoutPayment` 3297–3303行（延滞が閾値超のときだけ日数を返す）

2. **何がおかしいか**  
   「延滞の定義」が persistence フォールバック 10、別キャッシュデフォルト 30、DB シード 10。一般的な 30 日延滞（PAR 30）と食い違う。`getDaysWithoutPayment` は閾値以下なら 0 を返す（延滞中でも「支払い無し日数」が 0）。

3. **仕様である可能性**  
   MFI 既定の lateness は 10 日（週次回収）。30 は dormancy と混同した定数残骸。レポートの PAR 計算が 10 日閾値前提。

4. **刷新時の扱い**  
   **本番 `prd_type.lateness_days` を正とし、コードフォールバックをそれに合わせる。** 10 と 30 を「正しい方に揃える」と PAR・バッチが変わる。  
   確認先: リスク・報告（View Lateness and Dormancy Definition）。

**確信度: 高（値の分裂） / 中（どちらが業務の正か）** / **DB 値が仕様。コード 30 は欠陥寄り**

---

## 15. 貯蓄利息の日数は「区間初日を含む」 (+1)

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/accounts/savings/interest/InterestCalculationPeriodDetail.java` 84–88行

2. **何がおかしいか**  
   `Days.daysBetween(start, end)` に、初回取引が区間より前なら **+1**。一般的な exclusive end や「預入当日無利息」と異なる inclusive カウント。ローン日次は Joda `Days.daysIn(interval)` で +1 しない。

3. **仕様である可能性**  
   貯蓄は「期間の両端を利息日に含める」または「期初残高は全日利息」。既存の利息転記バッチ・通帳残高がこの日数。

4. **刷新時の扱い**  
   **貯蓄利息は現行踏襲。** ローンの日数計算と「揃える」と利息額が変わる。  
   確認先: 貯蓄商品（利息計算期間・転記頻度）。

**確信度: 中〜高** / **仕様寄り**

---

## 16. `Money.round` が小数桁ではなく有効数字 13 桁の MathContext

1. **ファイルと行番号**  
   `Money.java` 46–60, 216–228行（FIXME: are we loosing precision here）  
   内部精度 13 はスキーマ `DECIMAL(10,3)` コメントに基づく

2. **何がおかしいか**  
   `divide(..., new MathContext(13, HALF_UP))` は **有効数字**制限。小数第 N 位の丸めではない。大きな元本 × 小さな round-off multiple（0.01）で有効数字が足りない、と FIXME が指摘。続く `setScale(0, roundingMode)` で「倍数への丸め」を実現している。

3. **仕様である可能性**  
   現行の初期/最終/通貨丸め（50 パイサ単位など）の数字そのもの。精度ロスは極端な桁でのみ顕在化。中小額ローンでは「仕様通りの丸め結果」として定着。

4. **刷新時の扱い**  
   **丸め結果の回帰テストを現行値で固定してから内部実装だけ直す。** 見た目の金額が 1 単位でも変わると領収書・GL が合わなくなる。  
   確認先: 会計ルールの round-off multiple。

**確信度: 中〜高** / **結果は仕様。実装は欠陥になりうる**

---

## 17. センター階層なしのとき役職 ID 1 と 2 を除外

1. **ファイルと行番号**  
   `CenterServiceFacadeWebTier.java` 319–327行  
   `GroupServiceFacadeWebTier.java` 481–489行（同一ロジックのコピペ）  
   シード: `position` 1→lookup 186, 2→187（Center Leader / Center Secretary）

2. **何がおかしいか**  
   名前やフラグではなく **主キー 1, 2** で除外。カスタム役職を 1/2 に入れ替えた DB では誤除外。逆に ID を変えたセンター役職は階層なし MFI に出続ける。

3. **仕様である可能性**  
   標準マスタでは 1/2 がセンター専用。センター階層を使わない機関向けの UI フィルタ。

4. **刷新時の扱い**  
   **標準シード前提なら踏襲。** 役職をカスタマイズしているか確認。刷新時は「センター専用フラグ」へ。  
   確認先: 組織階層・顧客役職マスタ。

**確信度: 高** / **仕様（標準マスタ前提）**

---

## 18. 未永続の手数料/罰金 ID の代わりに `hashCode()` を使う（MIFOS-4517）

1. **ファイルと行番号**  
   `LoanScheduleEntity.java` 582–584, 617–619行  
   `LoanTrxnDetailEntity.java` 160–162, 172–174行

2. **何がおかしいか**  
   `feeId == null` / `penaltyId == null` のとき allocation マップのキーが `hashCode()`。永続化前後でキーが変わり、衝突しうる。3箇所に同じコメント付きコピペ。

3. **仕様である可能性**  
   「保存前の新規手数料に対する入金割当」を動かすための一時キー。画面上は一回のリクエスト内で完結していれば問題化しない。バッチや再読込では割当がずれる。

4. **刷新時の扱い**  
   **同一リクエスト内の割当が現行通りになるなら内部キーは UUID 等に替えてよい。** 既存 DB には hashCode は残らない想定。  
   確認先: 入金と同時に手数料を載せる操作、MIFOS-4517 の残件。

**確信度: 高（workaround 明示）** / **技術的負債。対外的な金額仕様ではない**

---

## 19. 監査ログがプラットフォームデフォルト文字コードで `byte[]` を文字列化

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/framework/components/audit/util/helpers/InterceptHelper.java` 142, 172, 495, 525, 558, 588行  
   対比: アプリの他経路は UTF-8 フィルタ（`CharacterEncodingFilter`, `LoginFilter`）

2. **何がおかしいか**  
   `new String((byte[]) ...)` は JVM デフォルト。Linux UTF-8 と Windows 系で監査のバイナリ/テキスト項目が変わる。日付変換失敗時は `toString()` にフォールバック（空 catch 的）。

3. **仕様である可能性**  
   対象が ASCII のみなら実害なし。非ラテン顧客名を byte[] で持っている場合、サーバ OS 依存の mojibake が「昔からの監査表示」になっている。

4. **刷新時の扱い**  
   **新規は UTF-8 固定でよい。** 既存監査行の再解釈は、過去表示と一致させるか確認。  
   確認先: 監査ログをコンプライアンスがどう保存しているか。

**確信度: 高（API 仕様） / 中（実データが byte[] か）** / **欠陥寄り。ASCII 運用なら影響小**

---

## 20. ファイルアップロードが DB ロールバック後も `true` を返す

1. **ファイルと行番号**  
   `LoanFileServiceFileSystem.java` 50–56, 101–107行  
   `ClientFileServiceFileSystem.java` 50–56行（同一コピペ）

2. **何がおかしいか**  
   `IOException` だけ `false`。その他は rollback して **`return true`**。ディスク上にファイルが残り DB に行が無い、またはその逆に近い不整合を成功扱い。

3. **仕様である可能性**  
   低い。成功を返す業務理由は見当たらない。ただし「成功と出たので再アップロードしない」運用が、欠落メタデータと共存している可能性。

4. **刷新時の扱い**  
   **修正すべき（rollback 後は false）。** 確認は「アップロード成功なのに一覧に出ない」問い合わせの有無程度。

**確信度: 高** / **欠陥（業務依存の可能性は低い）**

---

## 21. 権限定数 `ADMINISTER_REPORTPARAMS` と `ADMINISTER_REPORTDS` が同一 ID 142

1. **ファイルと行番号**  
   `appdomain/src/main/java/org/mifos/security/util/SecurityConstants.java` 366, 414–416行  
   コメント: `FIXME: both use the same ID? Is this a mistake?`  
   `ADMINISTER_REPORTS` も 142。ActivityMapper がレポートパラメータ・データソース・レポート管理に同じ ID を割当。

2. **何がおかしいか**  
   3つの「別権限」が同じ short。ロール画面では分離できない。DB の activity シードが 142 一つなら、**コードと DB が一致した仕様**。

3. **仕様である可能性**  
   レポート周りは一括権限。定数を分けたのは後付けで ID を増やさなかった。

4. **刷新時の扱い**  
   **DB の activity id を確認してから。** 142 が一つなら踏襲。分けるならマイグレーションとロール再設定が必要。  
   確認先: セキュリティ／レポート管理者ロール。

**確信度: 高** / **仕様（シードと一致しているなら）。FIXME は実装者の疑い**

---

## 22. 日数計算がミリ秒÷86400000 の整数除算

1. **ファイルと行番号**  
   `Utilities.getDaysInBetween`（`accounts/loan/schedule/utils/Utilities.java` 27–37行）— 時刻を落とさない  
   `DateUtils.getNumberOfDaysBetweenTwoDates` 604–610行 — 日付切り捨て後に同じ除算  
   延滞利息: `Schedule.java` 98–102行

2. **何がおかしいか**  
   固定 24 時間日。DST で 23/25 時間の日をまたぐと 1 日ずれる。`Utilities` は時刻付きのままで、同日の 10:00→翌日 09:00 が 0 日。コメント `TODO Refine this date comparison logic` が `Schedule.java` 145–175行に繰り返し。

3. **仕様である可能性**  
   サーバを単一タイムゾーン・会議日を日付のみで持てば実害なし。日付だけの比較が「その日の回収分は延滞にしない」業務に乗っている。

4. **刷新時の扱い**  
   **日付（LocalDate）比較に揃えるのは正しい方向だが、DST 境界の延滞利息をサンプル計算してから。**  
   確認先: サーバ TZ、休日・会議日の持ち方。

**確信度: 中〜高** / **単一 TZ 運用なら仕様相当。DST は欠陥**

---

## 参考（確信度低め / 推測と明記）

| 箇所 | 観察 | 推測の弱さ |
|------|------|------------|
| `Money.hashCode` が `intValue()`（`Money.java` 252–253、テストが固定） | equals は小数込み、hash は整数部のみ | Map キーに Money を多用していなければ業務影響は小さい |
| `Money.subtract` が `money.getCurrency()`（142行） | 通貨チェック後は同一 | 挙動差はほぼ無い。コード臭い |
| `AccountingDataCacheManager` の小数桁デフォルト 1（137–141行） | 本体会計ルールと共有していない | Tally 出力の桁がアプリと違う可能性。エクスポート利用機関に確認 |
| `GroupLoanAccountServiceFacadeWebTier` が HALF_EVEN と HALF_UP 混在（700, 719行） | グループ按分の端数 | どのメンバが 0.01 多いかの差。グループローン利用時のみ |
| `ApplicationInitializer` の MIFOS-5722 等を catch して起動継続 | 移行失敗でもサービスイン | 「止めない」運用仕様か、単に甘いエラー処理か未確認 |
| `LoanBO.applyMifos5722Fix` の fee 失敗を printStackTrace のみ（4169–4187行） | メンバと親の手数料不一致 | 一度きりのデータ修復。再実行前提なら仕様 |
| `ConfigConstants.INTEREST_DAYS_DEFAULT=365` vs `ConfigurationConstants.INTEREST_DAYS=360` | 定数が不一致 | 実行時は設定ファイル。未設定時のどちらが効くかは要トレース |
| `CollectionSheetServiceImpl` の null 時 currency `1` vs `-1`（534 vs 551行） | コピペ差 | `Math.max` で吸収され、目に見える金額差は出にくい |

---

## 刷新時の横断的な勧め

1. **利息・丸め・完済判定・日付形式は「バグ修正」扱いにしない。** 現行値でゴールデンテストを先に固定する。  
2. **360 vs 365 は経路ごとに効き方が違う**（月次無視、日次 365 固定、週次・貯蓄は設定）。設定画面の説明と実装が一致していない。  
3. **空 catch の多くは「見つからない＝デフォルト」という業務フォールバックの書き方。** 例外型を狭め、フォールバック自体は残すかどうかを業務に聞く。  
4. **マジックナンバー 1（現金、必須貯蓄、英語ロケール、システムユーザ、役職）はシードデータとセット。** ID を振り直すと権限・UI が壊れる。
