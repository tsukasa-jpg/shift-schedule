# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## デプロイ

```bash
# 編集後、GitHub Pages に反映（このリポジトリ内のファイルを直接編集して push）
git add shift_schedule.html
git commit -m "変更内容の説明"
git push origin main
```

公開URL: https://tsukasa-jpg.github.io/shift-schedule/shift_schedule.html  
（push 後、GitHub Pages に反映されるまで1〜2分かかる）

`C:\Users\user\workspace\shift_schedule.html` は古い作業コピー。**編集はこのリポジトリの `shift_schedule.html` を直接行う**。編集後に workspace 側へも同期する場合は `Copy-Item` で上書きコピーする。

## アーキテクチャ概要

**単一ファイル構成**：`shift_schedule.html` 1ファイルに HTML／CSS／JavaScript が全て含まれる。サーバー不要でブラウザのみで動作。ビルド・lint・テストの仕組みは無い（ファイルを直接編集してブラウザで開く／デプロイして確認する）。

### データ構造（グローバル変数）

```javascript
staffList     // string[]  スタッフ名一覧（表示順）
shiftData     // { periodKey: { staffName: { "YYYY-MM-DD": shiftCode } } }
staffSkills   // { staffName: {
              //     type: "パート" | "社員",
              //     shifts: string[],              // 担当可能シフトコード（誕・有給・要は除外）
              //     workSat: bool,                 // 土曜出勤フラグ
              //     workSun: bool,                  // 日曜・祝日出勤フラグ（シフト勤務の社員が対象。COMPANY_HOLIDAYSの土日一括休業を上書きする）
              //     workSkills: string[],          // 作業スキル一覧
              //     regularDaysOff: number[],      // 定休曜日（0=日〜6=土）毎週繰り返し
              //     requestedDaysOff: string[],    // 希望休（"YYYY-MM-DD"）特定日
              //     yearEndOff: { start, end },    // 年末年始休み（"YYYY-MM-DD"〜"YYYY-MM-DD"、空=なし）。社員とパートで期間が違うため個人設定。
              //                                    // isRequestedDayOff() に含めてあるので、自動作成・Phase2・連勤トリムでは希望休と同じ扱い（「休」）
              //     fixedShifts: { [dow]: code },  // 曜日別 固定シフト（0=日〜6=土 → シフトコード）自動作成で優先割当
              //     paidLeaveDays: string[],       // 有給休暇（"YYYY-MM-DD"）特定日。自動作成時に自動で「有給」を設定
              //     healthCheckDays: [             // 健康診断（"YYYY-MM-DD"指定）
              //       { dk: "YYYY-MM-DD", type: "off"|"work" }
              //       // off  = 一日休み  → 自動作成時に自動で「健診休」シフトコードを設定
              //       // work = 終了次第出勤 → シフトコードは変更せず、シフト表セルに「健」バッジを表示するのみ
              //     ],
              //     hourlyWage: number,            // 時給
              //     maxConsecutive: number,        // 最大連勤日数（0=制限なし）
              //     dateConstraints: [             // 日付別の要望・制約
              //       { dk: "YYYY-MM-DD", type: "work"|"memo",
              //         start?: "HH:MM", end?: "HH:MM",  // (work) 要望勤務の開始・終了時刻（30分単位）
              //         text?: string                    // (memo)
              //       }
              //     ],
              //     birthMonth: number,             // 誕生月（1-12、0=未設定）
              //     birthDay: number,               // 誕生日（1-31、0=未設定）
              //   } }
workSkillReqs // { wsName: { dow(0-6): required_count } }
bikoNotes     // { periodKey: string }
paidLeaveData // { staffName: { "YYYY": { granted: N } } }  YYYY = 年度開始年
```

**紛らわしい名前に注意**: `staffSkills[name].paidLeaveDays`（特定日を有給にする指定・スタッフ管理画面）と `paidLeaveData`（年度ごとの有給付与日数・有給管理ダイアログ）は別物。前者は自動作成が読む入力、後者は手動入力される年間の付与数（`getPaidLeaveUsed()` 等の集計は `shiftData` 上の実際の `有給` コード数を数える）。

作業スキル一覧（`WORK_SKILLS`定数）: `['調整作業', 'プライス貼り', 'EC', '野菜BOX', '西友', '配送', '積み込み', '営業', '総務経理']`（各スキルの色・略記は `WS_STYLE` で定義。`WORK_SKILLS` に追加すればスタッフ管理のスキルチップ・作業要件設定ダイアログの両方へ自動反映される。`積み込み`＝トラック荷積み担当、`野菜BOX`＝野菜BOXピッキング）

### 期間の仕組み（重要）

表示単位は「1ヶ月」ではなく **16日〜翌月15日** の固定期間。

```javascript
function getPeriodDays()  // 当月16日〜末日 + 翌月1日〜15日 を返す
function periodKey()      // `${currentYear}-${pad2(currentMonth)}-16`
// currentYear/currentMonth は期間の「前半月」を指す
// 例: 2026年1月期 = "2026-01-16" → 2026/1/16〜2026/2/15
```

### データ保存・同期フロー

```
シフト変更
  → setShift() → saveData()
    → _saveLocal()        → localStorage['shiftAppV4']（即時・オフライン対応）
    → saveDataToSupabase() → Supabase DB テーブル shift_app_data（id='main'）
```

起動時は `loadDataFromSupabase()` で Supabase の `updated_at` とローカルを比較し、新しい方を使う。複数PC間のデータ同期はこの仕組みで実現。アプリ本体（HTML）は GitHub Pages で配布。

### 自動作成ロジック（`runAutoCreate()`）

Phase 1 → Phase 2 の2段階:

1. **Phase 1**: 各スタッフのシフトスキルをローテーションで割り当て。以下の優先順位で除外・制約を適用:
   - `isBirthday()`（`birthMonth`/`birthDay` が当日と一致）→ 強制「誕」（最優先）
   - `isPaidLeaveDay(name, y, m, d)`（`paidLeaveDays` に日付が一致）→ 強制「有給」。スタッフ管理画面の「有給休暇（特定の日付）」で登録した日を自動で有給扱いにする（`希望休`と同じ日付リスト形式のUIパターン）
   - `getWorkRequest(name, dk)`（`dateConstraints` に `type: 'work'` があり日付が一致）→ 強制「要」（要望勤務）。他のすべての休みルールより優先される。他のシフトコードと違い `要` の実際の時間（開始・終了）は固定値ではなく、その日の `dateConstraints` エントリの `start`/`end` から都度算出される（`getWorkRequestLabel`/`getWorkRequestHours`）
   - 社員の会社カレンダー休業日 → 「休」。**ただし** 土曜=`workSat`、日曜・祝日=`workSun` が true のスタッフはこの上書きから除外される（`isWeekendOverride`）。`COMPANY_HOLIDAYS` には土日が丸ごと含まれているため、この除外がないと配送等のシフト勤務の社員が個人設定で出勤扱いにしても常に休みへ強制されてしまう
   - `isRequestedDayOff`（特定日の希望休）→ 「休」。**固定シフトより優先**（下記より前に評価）
   - `getFixedShiftForDate(name, y, m, d)`（`fixedShifts` にその曜日のエントリがある）→ その固定シフトコードを割当。**土日休オプション・定休日・ローテーションより優先**。ただし上の「誕生日・要望勤務・社員の会社休業日・希望休」には負ける
   - `optSunRest` が ON かつ日曜・祝日（`workSun=false` の場合）→ 「休」
   - `optSatRest` が ON かつ土曜（`workSat=false` の場合）→ 「休」
   - `isRegularDayOff` / `isRequestedDayOff` → 「休」
   - 上記のいずれにも該当しなければ `baseSkills`（`誕`・`要` を除いたシフトスキル）をローテーションで割り当て
   - 連勤制限（`maxConsecutive`）: Phase 1 後に連続勤務をスキャンして超過分を「休」に変更。**前期以前から続く連勤も通算する**（`getIncomingStreak()` で前期末から遡って連勤日数を数え、当期の連勤カウントの初期値にする。前期が丸ごと出勤で埋まっている場合はさらに前の期も遡る、最大12期＝1年分）

2. **Phase 2**: 作業要件が未達の日について、休み中の該当スキル保持者を出勤に変更。定休日・希望休・社員の会社休日・**連勤上限**は上書きしない（`wouldExceedMaxConsecutive()` でPhase2の割り当てが連勤上限を超えないか事前チェックする。当期の先頭まで遡っても休みが見つからない場合は `getIncomingStreak()` で前期以前の連勤も加算する。Phase1末尾の連勤トリムはPhase1終了時点のデータしか見ないため、Phase2でこのチェックがないと「休みへの変更」で確保したはずの連勤制限がPhase2の穴埋めで再び上書きされてしまう）。要望勤務（`要`）が設定されている日はPhase1の時点で「休」以外になっているため、Phase2の穴埋め候補（`c === '休'`のスタッフのみ）に含まれることはない。

**重要な制約**: `誕`（誕生日休暇）・`要`（要望勤務）はシフトスキルチップに表示しない・ローテーションから除外。`誕`は`birthMonth`/`birthDay`、`要`は`dateConstraints`（`type:'work'`）が設定されていれば自動作成時に自動セットされる（スタッフ管理画面の「要望・制約」で設定）。

### 要望勤務（`要`）

特定の日だけ通常のシフトスキルにない時間帯で働きたい、という要望をそのまま実際の勤務として自動作成に反映する仕組み。

- 入力: スタッフ管理の「要望・制約」で日付＋開始時刻＋終了時刻（`DC_TIME_OPTIONS` の `<select>`、6:00〜22:00の30分刻み。ブラウザ標準の `<input type="time">` はピッカーの表示が分かりにくいという指摘で置き換えた）を追加 → `dateConstraints` に `{ dk, type: 'work', start: 'HH:MM', end: 'HH:MM' }` として保存
- **過去日の登録は一覧（`buildDcTags`）に表示せず、データは残す**。シフト表の `要` セルは表示ラベル・労働時間をその日の `dateConstraints` から都度算出するため、登録を削除すると `要` としか表示されず労働時間0になる（実際に一覧が長くなって過去分を×で消し、この状態になった）
- 終了時刻の横の「最終まで」チェックで `end: '最終'`（定数 `WORK_REQ_LAST`）を保存できる（業務が終わり次第終了＝終わり仕舞い）。表示は `14-最終`。労働時間の集計では `WORK_REQ_LAST_HOURS_END`（`'22:00'`、繁忙期に21:00から変更。閑散期に戻す場合はこの定数1か所を変える）で終わったものとして数える
- `SHIFTS` 配列に `{ code: '要', label: '要望勤務', time: '-', h: 0, ... }` として登録されているが、`h`/`time` はダミー値（実際の時間は固定ではなく日付ごとに異なるため）
- 表示ラベル・実労働時間は `getWorkRequestLabel(name, dk)` / `getWorkRequestHours(name, dk)` で都度その日の `dateConstraints` から算出する（`renderTable()`・`buildHalfTableHTML()`・月間総労働時間の集計すべてで共通）。ラベルは分単位が00なら省略（例: `9-12`）、30分単位なら `9:30-12:30` のように表示
- **旧形式からの移行**: 以前は `type: 'endBy'|'startFrom'` ＋時刻（時間単位のみ）で「既存シフトコードを絞り込むフィルター」として機能していたが、絞り込んだ結果シフトが1つも残らない場合に**制約を無視してしまうバグ**があった。現在は「フィルター」ではなく「その時間帯で直接勤務させる」方式に変更し、`migrateLegacyData()`（`loadData()`/`loadDataFromSupabase()` 共通）で旧データを自動変換する: `endBy(H)` → `09:00〜H:00`、`startFrom(H)` → `H:00〜20:00`（開店・閉店時刻は目安の仮定値）

### 日替わり実習生（セルに当日の実習生名）

常時いる実習生とは別に、9人ほどの実習生のうち日替わりで2人来る分を「実習生A/B」のような枠の行で管理するための機能。

- 対象行: スタッフ管理の「日替わり実習生の枠」チェック（`staffSkills[name].traineeSlot`）がON、または名前が `実習生` で始まる行（`isTraineeSlot()`）
- データ: `traineePool`（名簿 string[]）と `cellNames`（`{ periodKey: { staffName: { dk: 実習生名 } } }`）。どちらも localStorage・Supabase の保存/読込に追加済み。シフトコードは `shiftData` のまま（時間・集計は従来どおり）
- 入力: 対象行のセルをクリック → ポップアップ下部「この日の実習生」で名前を選ぶ（名簿への追加・×で名簿から削除。削除しても入力済みの日は残る）
- 表示: `withTraineeName()` がシフト（上）＋名前（下）の2行にする（`renderTable`・`buildHalfTableHTML` 共通）。シフトを空白/休にすると名前も消える。「この期間をクリア」で `cellNames[pk]` も消える
- 印刷: 月間は6.5px、半月は8px。5文字（ソムチャイ）までA4月間で収まることをPDF化して確認済み

### 主要関数

| 関数 | 役割 |
|---|---|
| `renderTable()` | メインのシフト表を全列再生成 |
| `openPopup(td, si, di)` | セルクリック時のシフト選択ポップアップ |
| `buildHalfTableHTML(half)` | 印刷用テーブルHTML生成（'first'=1-15日 / 'second'=16-末日） |
| `halfBikoHtml()` | 半月印刷用の備考欄HTML文字列を生成（`buildHalfTableHTML` の末尾に連結して使う） |
| `doHalfPrint(html)` | `#half-print-area` に HTML を注入して `body.printing-halves` で印刷 |
| `wouldExceedMaxConsecutive(name, dayIdx, days, pk)` | dayIdx日を出勤扱いにすると連勤上限を超えるか判定（Phase2専用、直前日から遡ってカウント。当期先頭で途切れなければ前期以前も通算） |
| `getIncomingStreak(name, y1, m1)` | y1年m1月16日開始の期間に入る時点での連続勤務日数を、前期（以前）を遡って算出 |
| `getPeriodDaysFor(y1, m1)` | 任意の期間開始年月の日付リストを返す（`getPeriodDays()` は現在表示中の期間版） |
| `getFixedShiftForDate(name, y, m, d)` | その曜日に `fixedShifts` の固定シフトが設定されていればそのコードを返す（なければ null）。スタッフ管理の「固定シフト」欄で曜日ごとに設定 |
| `getWorkRequest(name, dk)` | その日の要望勤務（`type:'work'`）の `dateConstraints` エントリを返す |
| `getWorkRequestLabel(name, dk)` / `getWorkRequestHours(name, dk)` | 要望勤務の表示ラベル／拘束時間数を算出 |
| `migrateLegacyData()` | 旧データ形式（`配送`コード・旧`endBy`/`startFrom`制約）を現行形式へ変換。`loadData()`/`loadDataFromSupabase()` 共通 |
| `getTodayPeriod()` / `isFuturePeriod()` | 今日が属する期間の開始年月／表示中の期間が今期より先か。自動作成の来期警告（モーダル内の`#autoFutureWarn`＋実行時`confirm`）と「この期間をクリア」ボタンの有効判定に使う |
| `updateClearPeriodBtn()` | `renderTable()`冒頭で呼ばれ、`#clearPeriodBtn`を来期以降のみ有効にする。クリアは`delete shiftData[pk]`のみ（備考・他期間は不変）。今期・過去の期間は有給集計・連勤通算に使われるため消せない設計 |
| `onAuthChange(session)` | Supabase Auth セッション変化時に UI 表示を切り替える |
| `doLogin()` | ログインフォームの値で `signInWithPassword` を呼ぶ（async） |

### 印刷の仕組み

- **A4横・A3横**（通常月間印刷）: `printWithPageSize(size)` でページサイズを動的注入して `window.print()`。`#biko-section` は通常の DOM 要素として `@media print` CSS で表示される。
- **前半のみ・後半のみ・両面印刷（A4横）**: `printHalfMonth(half)` / `printBothHalves()` → `doHalfPrint()` で `#half-print-area` に前半・後半の独立テーブルを生成。`body.printing-halves` クラスで `#half-print-area` 以外を `display: none !important` にして印刷。備考欄は `halfBikoHtml()` で HTML 文字列として生成し、最後の `half-print-section` の末尾に連結して埋め込む（`#biko-section` DOM 要素は `body.printing-halves` で非表示になるため）。
- **要望勤務ラベルの印刷**: `14-最終`・`9:30-12:30` などはA4月間印刷の日付列（約8.5mm）に8pxで収まらず切れていたため、セルの中身は `workRequestCellHtml()` で `<span class="wreq">` に包み、`-` の後に `<wbr>` を入れている。印刷時は `#shiftTable .wreq` を6.5px（半月印刷は `.half-tbl .wreq` を8px）・`white-space: normal` にして、必要なら2行に折り返す。さらに `:` を含むラベル（`13-18:30` 等）は1行でもヘッドレス計測上は収まるが実機プリンタでは端が切れたため、`.wreq-long`（`max-width: 3.6em`）で必ず `-` の後で2行にする。検証はCDPの `Page.printToPDF` → Windows.Data.Pdf でPNG化して目視するのが確実（印刷メディアのエミュレーション計測だけでは不十分）
- **背景色の印刷**: セルの背景色はブラウザのデフォルト設定では印刷されない。`print-color-adjust: exact` と `-webkit-print-color-adjust: exact` を `@media print` 内のセルセレクタに付与して強制出力している。

### 作業要件カバレッジの可視化

`tfoot` 内に「▼ 作業スキルカバレッジ（実績 / 必要）」セクション（`WORK_SKILLS` ごとの実績/必要人数、`ws-ok`/`ws-ng` で色分け）が既にあるが、スタッフ数が多いと表の最下部までスクロールしないと見えない。そのため `#app-header` 内に `#wsCoverageBadge`（常時表示のバッジ）を追加し、`renderTable()` 内で以下を計算して即時反映する:

- 期間内の全日 × `WORK_SKILLS` の組み合わせのうち `getWsReq(ws, dow) > 0` のセル数（`wsReqCells`）と、実績が必要数に満たないセル数（`wsShortfallCells`）を集計
- `wsReqCells === 0`（作業要件が一件も設定されていない）→ バッジ非表示
- `wsShortfallCells > 0` → 赤バッジ「⚠ 作業要件 N件未達」
- それ以外 → 緑バッジ「✓ 作業要件 充足」
- バッジクリックで `#wsCoverageTitleRow`（tfoot内カバレッジセクションの見出し行）まで `scrollIntoView`

### 有給管理・年間休日集計（`openPaidLeaveDialog()`）

「年度」は **4月始まり〜翌3月終わり** （`currentFiscalYear()` は `currentMonth >= 4 ? currentYear : currentYear - 1` で推定）。`getFiscalPeriodKeys(fy)` が年度に対応する12個の期間キー（`fy-04-16`〜`fy+1-03-16`）を返し、以下の集計関数はすべてこの12期間の `shiftData` をスキャンして算出する（保存された値ではなく都度計算）:

- `getPaidLeaveGranted(name, fy)`: `paidLeaveData` に保存された付与日数（唯一の保存値。手動入力）
- `getPaidLeaveUsed(name, fy)`: シフトコードが `有給` の日数
- `getAnnualWorkCount(name, fy)`: `休`・`誕`・`有給` 以外の出勤日数
- `getAnnualHolidayCount(name, fy)`: `休`＋`誕`＋`有給` の合計

### 祝日・会社休日

- `HOLIDAYS` オブジェクト: 国民の祝日（2025〜2027年分ハードコード）
- `COMPANY_HOLIDAYS` Set: 会社年間休日（2026/4〜2027/3分ハードコード）
- 年度追加が必要な場合は両定数を直接編集する

### シフト定義の変更

`SHIFTS` 配列（ファイル上部）を編集する。`h` は拘束時間（実労働時間は `getPaidH(h)` で休憩控除済みに変換）。`誕`・`要`・`有給`・`健診休`・`休` はシフトスキルの選択対象外（`shiftChips` 生成時に `.filter(s => s.code !== '有給' && s.code !== '誕' && s.code !== '要' && s.code !== '健診休')` で除外）。

### 健康診断（`健診休` シフトコード + 出勤バッジ）

スタッフ管理の「健康診断（特定の日付）」で日付＋種別（`一日休み` / `終了次第出勤`）を登録する（`healthCheckDays` に保存）。

- `type: 'off'`（一日休み）: `runAutoCreate()` Phase 1 で `isHealthCheckOffDay()` が最優先級（`誕`・`有給`の直後）でチェックされ、自動で `健診休` シフトコードを設定する。`健診休` は `誕`/`有給` と同様の「実労働時間0の特殊シフト」で、シフト表・集計列にそのまま表示される。
- `type: 'work'`（終了次第出勤）: シフトコード自体は変更しない（通常どおりローテーション等で決定される）。`isHealthCheckWorkDay()` が true の日は、`renderTable()`/`buildHalfTableHTML()` でセルに `.cell-kenshin-work` クラスを付与し、CSS の `::after` で右下に「健」バッジを重ねて表示するのみ（画面・印刷とも表示）。

```javascript
{ code: '早③', label: '早番③', time: '9:00～15:30', h: 6.5, bg: '#f4ee9c', fg: '#585800' }
```

**通し・DP・EC系（2026-12追加）**: 振分作業の通しは `DP`（デリバリープランナー、9:00〜20:00・11h。セル表記はDP、凡例は「デリバリープランナー(振分)」。凡例が長くなったので印刷時の凡例を7px・時刻6.5pxに縮小）、EC作業は `EC通し`（9:00〜20:00）・`EC早④`（9:00〜17:00）・`EC中①`（13:00〜20:00）として通常の `通し`・`早④` と区別する。`通し` 自体も残す（振分でもECでもない通し勤務がある＝君和田さん等）。既存の `通し`/`早④` データは自動変換していない（誰がどの作業の日か判別できないため、必要ならセルを手で直す）。新コードを使う人はスタッフ管理のシフトスキル・固定シフトにも追加しないと「⚠ スキル外」の赤枠が出る。凡例は `SHIFTS` の先頭〜`健診休` までを表示する（以前は `slice(0, 12)` 固定で、シフト追加時に誕・有給・健診休が押し出された）。

**重要**: `SKILL_SHIFTS = SHIFTS.slice(0, -1)` により **配列の最後の要素は必ずスキル選択対象外**になる。現在の最後の要素は `'休'`。新しいシフトを追加する場合は `'休'` の前に挿入すること。

### 土日カラーの CSS ルール（重要）

土日セルの色制御は以下の仕組みで機能している:

- **ヘッダー行**（`.dh-num`, `.dh-dow`, `.hn`）: `.d-sat`/`.d-sun` クラスを直接付与 → 青/赤で着色
- **出勤シフトセル**（メイン表）: `const cellDcCls = shift ? '' : dc` により `.d-sat`/`.d-sun` クラスを**付与しない**。インラインスタイルでシフト色を設定
- **出勤シフトセル**（半月印刷テーブル）: `const dcCls = s ? '' : dc` により同様にクラスを**付与しない**
- **非出勤セル**（休み・空白など）: `.d-sat`/`.d-sun` クラスが付与されるが、`.shift-cell.d-sat { background-color: #fff !important; }` および `.half-tbl td.d-sat:not(.hn) { background-color: #fff !important; }` で白背景に上書き

この仕組みにより「日付・曜日ヘッダーは土日色あり、出勤セルはシフト色、それ以外は白」が実現されている。

### Supabase 設定

`SUPABASE_URL` と `SUPABASE_ANON_KEY` はファイル上部にハードコード済み。テーブル名は `shift_app_data`、レコードIDは `'main'`（全データを1レコードで管理）。

### 認証（Supabase Auth）

**アーキテクチャ**: 閲覧（SELECT）は anonymous でも可、書き込み（INSERT/UPDATE/DELETE）は authenticated のみ許可する RLS ポリシーを Supabase 側に設定済み。

**状態変数**: `currentUser`（null = 未ログイン、User オブジェクト = ログイン中）

**UI 制御**:
- `#editor-actions` div: ログイン時のみ `display:flex`（作業要件設定・自動作成・スタッフ管理・有給管理ボタンを内包）
- `#bikoText` textarea: ログイン時のみ `readOnly = false`
- シフトセルの click / contextmenu: `currentUser` が null なら即 `return`（UI は動作するが何も起きない）

**セッション維持**: Supabase JS v2 がセッションを localStorage に自動保存。ページリロード時は `getSession()` で復元し `onAuthChange()` を呼ぶ。

```javascript
// セッション状態が変わるたびに呼ばれる（ログイン・ログアウト・リロード時）
function onAuthChange(session) { ... }

// signInWithPassword を呼んでログインする
async function doLogin() { ... }

// signOut を呼ぶ（onAuthStateChange 経由で onAuthChange が呼ばれる）
logoutBtn.addEventListener('click', async () => { ... })
```

**ユーザー管理**: Supabase ダッシュボード → Authentication → Users でユーザーを追加する（アプリ内にサインアップ画面はない）。
