# Wintrium UI Library

モダンなダークテーマ、**Lucide アイコン**、豊富なアニメーションを備えた Roblox 向けビルダー型 UI ライブラリです。  
`CanvasGroup` を使わないネイティブ `Frame` 構造のため、文字やアイコンがぼやけず高解像度で表示されます。

![Version](https://img.shields.io/badge/Version-v2.1.0-5882ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Roblox%20Luau-171717?style=flat-square)
![Icons](https://img.shields.io/badge/Icons-Lucide%20(49%20Built--in)-34d399?style=flat-square)

---

## 目次

- [特徴](#特徴)
- [導入方法（Loadstring / ModuleScript）](#導入方法)
- [クイックスタート](#クイックスタート)
- [API リファレンス](#api-リファレンス)
  - [1. Window（ウィンドウ）](#1-windowウィンドウ)
  - [2. Tab（タブ）](#2-tabタブ)
  - [3. Card（セクションカード）](#3-cardセクションカード)
  - [4. コンポーネント一覧（全13種）](#4-コンポーネント一覧全13種)
  - [5. 通知（Notify）＆モーダル（Dialog）](#5-通知notifyモーダルdialog)
  - [6. Flags システム](#6-flags-システム)
- [アニメーション一覧](#アニメーション一覧)
- [テーマカラー一覧](#テーマカラー一覧)
- [内蔵 Lucide アイコン一覧](#内蔵-lucide-アイコン一覧)

---

## 特徴

- **完全ビルダー API**：`Window` → `Tab` → `Card` → 各コンポーネントの階層で直感的に構築可能
- **ネイティブ高画質**：`CanvasGroup` を一切使用せず、文字・アイコン・枠線をくっきり描画
- **豊富なアニメーション**：
  - ウィンドウ開閉アニメーション **6種類**（開く・閉じるを個別設定可能）
  - タブ切替アニメーション **4種類**（カスケード・スライド・ズーム）
  - コンポーネント専用演出（リップル波紋、スクイッシュトグル、スライダー発光ハロー、シマーゲージ等）
- **49種の Lucide アイコン内蔵**：`"home"` や `"settings"` のように名前だけで指定可能（`rbxassetid://` や数値IDも対応）
- **標準機能完備**：ドラッグ移動、解像度自動スケーリング、リアルタイム検索フィルタ、最小化復元ピル、テーマリアルタイム変更

---

## 導入方法

### Loadstring で読み込む
`WintriumLib.lua` を GitHub Raw 等にホストし、以下で読み込みます。

```lua
local Wintrium = loadstring(game:HttpGet("https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/WintriumLib.lua"))()
```

### Roblox Studio（ModuleScript）で読み込む
`ReplicatedStorage` などに `ModuleScript`（名前: `WintriumLib`）として配置します。

```lua
local Wintrium = require(game.ReplicatedStorage:WaitForChild("WintriumLib"))
```

---

## クイックスタート

```lua
local Wintrium = loadstring(game:HttpGet("https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/WintriumLib.lua"))()

local Window = Wintrium:CreateWindow({
	Title = "Wintrium",
	Subtitle = "Version: v0.0.1",
	Icon = "brand",
	Theme = "Wintrium Blue",
	OpenAnim = "Pop",
	CloseAnim = "SlideUp",
	TabAnim = "Cascade",
	ToggleKey = Enum.KeyCode.RightShift,
	ConfirmClose = true,
})

Window:AddSectionTitle("FEATURES")
local MainTab = Window:CreateTab({
	Name = "Home",
	Subtitle = "Dashboard",
	Icon = "home",
})

local Card = MainTab:AddCard({
	Title = "Controls",
	Icon = "sliders",
	Side = 1, -- 1 (左カラム) / 2 (右カラム)
})

Card:AddToggle({
	Flag = "MyToggle",
	Name = "Enable Feature",
	Description = "機能のオン/オフを切り替えます",
	Default = true,
	Callback = function(value)
		print("Toggle:", value)
	end,
})

Card:AddSlider({
	Flag = "MySlider",
	Name = "Field of View",
	Min = 60,
	Max = 110,
	Default = 70,
	Step = 1,
	Suffix = "°",
	Callback = function(value)
		print("Slider:", value)
	end,
})

Window:Notify({
	Title = "Loaded",
	Message = "Wintrium UI の読み込みが完了しました。",
	Type = "Success",
})
```

---

## API リファレンス

### 1. Window（ウィンドウ）

#### `Wintrium:CreateWindow(config)`
メインウィンドウを生成します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `Title` | `string` | `"Wintrium"` | サイドバーヘッダーのタイトル |
| `Subtitle` | `string` | `"Version: v2.1.0"` | タイトル下のサブタイトル／バージョン表記 |
| `Icon` | `string \| number` | `"brand"` | ヘッダーのロゴアイコン（Lucide名 / `rbxassetid://` / 数値ID） |
| `GuiName` | `string` | `"WintriumUI"` | 生成される `ScreenGui.Name`（同名GUIは自動で破棄） |
| `Parent` | `Instance` | `LocalPlayer.PlayerGui` | `ScreenGui` の配置先 |
| `Size` | `{ X: number, Y: number }` | `{ X = 1329, Y = 694 }` | ウィンドウ基準サイズ |
| `SidebarWidth` | `number` | `230` | 左サイドバーの横幅（px） |
| `Theme` | `string` | `"Wintrium Blue"` | プリセットテーマ名（[一覧](#テーマカラー一覧)） |
| `AccentColor` | `Color3` | `nil` | カスタムアクセントカラー（指定時は `Theme` より優先） |
| `OpenAnim` | `string` | `"Pop"` | 開くアニメーション（[一覧](#アニメーション一覧)） |
| `CloseAnim` | `string` | `"Pop"` | 閉じるアニメーション（[一覧](#アニメーション一覧)） |
| `TabAnim` | `string` | `"Cascade"` | タブ切替アニメーション（[一覧](#アニメーション一覧)） |
| `Animations` | `boolean` | `true` | 全アニメーションの有効／無効 |
| `ToggleKey` | `Enum.KeyCode` | `Enum.KeyCode.RightShift` | UIを開閉するショートカットキー |
| `Scale` | `number` | `1` | UI表示倍率（`0.5`〜`1.4`） |
| `ConfirmClose` | `boolean` | `false` | `×` ボタン押下時に確認モーダルを表示するか |

#### Window メソッド・プロパティ

| メソッド / プロパティ | 説明 |
| :--- | :--- |
| `Window.Flags` | `Flag` を指定した全コンポーネントのハンドル辞書 |
| `Window.ScreenGui` | 生成された `ScreenGui` インスタンス |
| `Window:AddSectionTitle(text)` | サイドバーに見出し（例：`"FEATURES"`, `"SYSTEM"`）を追加 |
| `Window:CreateTab(config \| string)` | 新しいタブを作成し `Tab` オブジェクトを返す |
| `Window:SelectTab(tabName)` | 指定した名前のタブに切り替え |
| `Window:Open(animOverride?)` | ウィンドウを開く（一時的なアニメ指定可） |
| `Window:Minimize(animOverride?)` | ウィンドウを最小化し、画面上部に復元ピルを表示 |
| `Window:Toggle(animOverride?)` | 開閉状態をトグル |
| `Window:Destroy(animOverride?)` | 閉じるアニメーション後に `ScreenGui` を完全破棄 |
| `Window:SetTheme(themeName \| Color3)` | アクセントカラーをリアルタイムで一括変更 |
| `Window:SetOpenAnim(animName)` | 開くアニメーションを変更 |
| `Window:SetCloseAnim(animName)` | 閉じるアニメーションを変更 |
| `Window:SetTabAnim(animName)` | タブ切替アニメーションを変更 |
| `Window:SetAnimationsEnabled(bool)` | アニメーション全体の ON/OFF 切替 |
| `Window:SetScale(scale)` | UI倍率を変更（`0.5`〜`1.4`） |
| `Window:SetTransparency(alpha)` | ウィンドウ背景透過度を変更（`0`〜`0.45`） |
| `Window:SetShadowEnabled(bool)` | 外側のドロップシャドウ（`UIShadow`）表示切替 |
| `Window:SetToggleKey(keyCode)` | UI開閉キーを変更 |
| `Window:Center()` | ドラッグしたウィンドウ位置を画面中央へリセット |
| `Window:ResetAll()` | 登録済み全コンポーネントをデフォルト値にリセット |

---

### 2. Tab（タブ）

#### `Window:CreateTab(config)`
```lua
local Tab = Window:CreateTab({
	Name = "Combat",
	Subtitle = "HUD & Controls", -- トップバーのパンくず表示
	Icon = "swords",
})
```
> 文字列のみ `Window:CreateTab("Combat")` で省略作成することも可能です。

#### `Tab:AddBanner(config)`
タブ最上部に横幅いっぱいのウェルカムバナーを追加します。
```lua
local Banner = Tab:AddBanner({
	Title = "Welcome back",
	Subtitle = "Wintrium UI v2.1",
	Badge = "ONLINE",       -- 省略可
	BadgeIcon = "shield",   -- 省略可
})

Banner:SetTitle("Updated Title")
Banner:SetSubtitle("Updated Subtitle")
Banner:SetBadge("ACTIVE")
```

#### `Tab:AddStatRow(statList)`
横並びのメトリクス（統計）カード行を追加します。戻り値のテーブルから各カードの値を動的更新できます。
```lua
local Stats = Tab:AddStatRow({
	{ Key = "FPS",  Title = "Frame Rate", Value = "60 FPS", Subtext = "Client FPS", Icon = "activity" },
	{ Key = "Ping", Title = "Latency",    Value = "45 ms",  Subtext = "Server RTT", Icon = "globe" },
})

-- 値を更新（第2引数 true でポップアニメーション付き）
Stats.FPS:SetValue("120 FPS", true)
Stats.FPS:SetSubtext("Smooth")
```

---

### 3. Card（セクションカード）

#### `Tab:AddCard(config)`
2カラム（左／右）のどちらかにコンポーネントをまとめるカードを作成します。

```lua
local LeftCard = Tab:AddCard({
	Title = "Main Settings",
	Icon = "wrench",
	Side = 1, -- 1 (左) または 2 / "Right" (右)
})
```

---

### 4. コンポーネント一覧（全13種）

#### ① Toggle（トグルスイッチ）
ノブが横に伸縮するスクイッシュ弾性アニメーション付きスイッチ。
```lua
local MyToggle = Card:AddToggle({
	Flag = "AutoSprint",
	Name = "Auto Sprint",
	Description = "移動時に自動でスプリントします",
	Default = false,
	Callback = function(enabled)
		print("AutoSprint:", enabled)
	end,
})

MyToggle.GetValue()             -- boolean
MyToggle.SetValue(true, false)  -- (value, silent?)
MyToggle.Toggle()               -- 状態を反転
MyToggle.Reset()                -- Default に戻す
```

#### ② Slider（スライダー）
ドラッグ時のつまみ拡大＆発光ハロー演出付き。**右クリックで初期値リセット**に対応しています。
```lua
local MySlider = Card:AddSlider({
	Flag = "FovSlider",
	Name = "Field of View",
	Description = "右クリックで初期値に戻せます",
	Min = 60,
	Max = 110,
	Default = 75,
	Step = 1,       -- 小数（0.1 など）も対応
	Suffix = "°",   -- 単位表記
	Callback = function(value)
		print("FOV:", value)
	end,
})

MySlider:GetValue()
MySlider:SetValue(90, false) -- (value, silent?)
MySlider:Reset()
```

#### ③ Button（ボタン）
クリック位置から広がるリップル波紋・押下バウンス・ホバーアイコン傾斜付き。
```lua
local MyBtn = Card:AddButton({
	Name = "Apply Preset",
	Description = "現在の設定を適用します",
	Icon = "check",
	Style = "Primary", -- "Default" | "Primary" | "Danger" | "Success"
	Callback = function()
		print("Clicked!")
	end,
})

MyBtn:SetText("Applied!")
```

#### ④ DualButton（2分割ボタン）
1行に2つのアクションボタンを左右均等に配置します。
```lua
Card:AddDualButton({
	Left = {
		Name = "Save",
		Icon = "save",
		Style = "Primary",
		Callback = function() print("Saved") end,
	},
	Right = {
		Name = "Reset",
		Icon = "rotate-ccw",
		Style = "Danger",
		Callback = function() print("Reset") end,
	},
})
```

#### ⑤ Dropdown（単一選択ドロップダウン）
アコーディオン伸縮＋選択肢の順次スライドインアニメーション付き。
```lua
local MyDrop = Card:AddDropdown({
	Flag = "Mode",
	Name = "Combat Mode",
	Description = "動作プリセットを選択",
	Options = { "Balanced", "Precision", "Aggressive" },
	Default = "Balanced",
	Callback = function(selected)
		print("Selected:", selected)
	end,
})

MyDrop:GetValue()
MyDrop:SetValue("Precision", false)
MyDrop:Refresh({ "Option A", "Option B" }, "Option A") -- 選択肢を動的差し替え
MyDrop:Reset()
```

#### ⑥ MultiDropdown（複数選択ドロップダウン）
チェックボックス形式で複数項目を同時にON/OFFできます。
```lua
local MyMulti = Card:AddMultiDropdown({
	Flag = "Indicators",
	Name = "HUD Indicators",
	Description = "表示する要素を複数選択",
	Options = { "Damage", "Crit", "Kill Feed", "Sound" },
	Default = { "Damage", "Sound" },
	Callback = function(selectedArray, selectedMap)
		print("Selected:", table.concat(selectedArray, ", "))
	end,
})

MyMulti:GetValue() -- string[]
MyMulti:SetValue({ "Damage", "Crit" }, false)
MyMulti:Reset()
```

#### ⑦ Input（テキスト／数値入力）
フォーカス時に下部アクセントラインが中央から広がるテキストボックス。
```lua
local MyInput = Card:AddInput({
	Flag = "ProfileName",
	Name = "Profile Name",
	Description = "Enterキーまたはフォーカス解除で確定",
	Placeholder = "Enter name...",
	Default = "Default",
	Icon = "edit-2",
	Numeric = false,      -- true で数値文字のみに制限
	ClearOnFocus = false, -- true でクリック時に既存文字を消去
	Callback = function(text, enterPressed)
		print("Input:", text, enterPressed)
	end,
})

MyInput:GetValue()
MyInput:SetValue("NewName", false)
MyInput:Reset()
```

#### ⑧ Keybind（キーバインド）
待機中は枠線がパルス発光し、`Esc` キーで変更キャンセル可能。
```lua
local MyKey = Card:AddKeybind({
	Flag = "ActionKey",
	Name = "Quick Action",
	Description = "クリックして任意のキーを入力",
	Default = Enum.KeyCode.F,
	OnPressed = function() -- Callback エイリアスも可
		print("Key pressed!")
	end,
	OnChanged = function(newKey)
		print("Key changed to:", newKey.Name)
	end,
})

MyKey:GetValue() -- Enum.KeyCode
MyKey:SetValue(Enum.KeyCode.G, false)
MyKey:Reset()
```

#### ⑨ ColorPicker（HSV カラーピッカー）
2D SVパッド、レインボー Hue スライダー、HEX表示、7色クイックプリセット内蔵。
```lua
local MyColor = Card:AddColorPicker({
	Flag = "AccentPick",
	Name = "Custom Color",
	Description = "クリックでカラーピッカーを展開",
	Default = Color3.fromRGB(88, 130, 255),
	Callback = function(color3)
		Window:SetTheme(color3)
	end,
})

MyColor:GetValue() -- Color3
MyColor:SetValue(Color3.fromRGB(52, 211, 153), false)
MyColor:Reset()
```

#### ⑩ ProgressBar（プログレスバー）
滑らかなゲージ伸縮＋光沢シマーアニメーション付き。
```lua
local Bar = Card:AddProgressBar({
	Name = "Download Progress",
	Default = 40, -- 0〜100
})

Bar:GetValue()
Bar:SetValue(85)                -- "85%" 表示
Bar:SetValue(100, "COMPLETE")   -- カスタムラベル上書き可
```

#### ⑪ Paragraph（説明ボックス）
折り返し自動リサイズ対応の情報カード。
```lua
local Info = Card:AddParagraph({
	Title = "Notice",
	Icon = "info",
	Content = "複数行の長い説明文やアップデート履歴などを記載できます。",
})

Info:SetTitle("Updated")
Info:SetContent("新しい本文")
```

#### ⑫ Label（バッジ付きステータス行）
```lua
local Status = Card:AddLabel({
	Text = "Connection",
	Icon = "check-circle",
	Badge = "ONLINE",
	BadgeColor = Color3.fromRGB(34, 197, 94),
})

Status:SetText("Server Status")
Status:SetBadge("IDLE", Color3.fromRGB(245, 158, 11))
```

#### ⑬ Divider（区切り線）
```lua
Card:AddDivider()            -- シンプルな1px線
Card:AddDivider("ADVANCED")  -- 中央見出し付き区切り線
```

---

### 5. 通知（Notify）＆モーダル（Dialog）

#### `Window:Notify(opts)`
画面右下にスライドインするトースト通知を表示します。
```lua
Window:Notify({
	Title = "Saved",
	Message = "設定を保存しました。", -- Content エイリアスも可
	Type = "Success",  -- "Info" | "Success" | "Warning" | "Error"
	Icon = "save",     -- 省略時は Type に応じたアイコンを自動選択
	Color = nil,       -- 省略時は Type に応じた色を自動選択
	Duration = 3.5,    -- 表示時間（秒）
})
```

#### `Window:Dialog(opts)`
ウィンドウ中央に確認用モーダルダイアログを表示します。
```lua
Window:Dialog({
	Title = "Reset Configuration?",
	Content = "すべての設定を初期値に戻します。よろしいですか？",
	Icon = "alert-triangle",
	Buttons = {
		{ Title = "Cancel" },
		{
			Title = "Reset",
			Style = "Danger", -- "Default" | "Primary" | "Danger"
			Callback = function()
				Window:ResetAll()
			end,
		},
	},
})
```

---

### 6. Flags システム

コンポーネント作成時に `Flag = "任意のキー"` を指定しておくと、`Window.Flags` からスクリプトのどこからでも値を取得・操作できます。

```lua
-- 値の取得
local fov = Window.Flags.FovSlider:GetValue()
local isEnabled = Window.Flags.AutoSprint.GetValue()

-- 値の変更（第2引数を true にすると Callback を発火させずに更新）
Window.Flags.FovSlider:SetValue(95, false)

-- 一括リセット
Window:ResetAll()
```

---

## アニメーション一覧

`Wintrium.OpenAnims` / `Wintrium.CloseAnims` / `Wintrium.TabAnims` からテーブルとして参照できます。

| カテゴリ | 指定できる名前 | 動きの特徴 |
| :--- | :--- | :--- |
| **OpenAnim / CloseAnim** | `"Pop"` | わずかな上下移動を伴う弾性ポップ（デフォルト） |
| | `"SlideUp"` | 画面下部からのスムーズなスライドイン／アウト |
| | `"SlideDown"` | 画面上部からのドロップイン／引き上げ収納 |
| | `"Elastic"` | スプリングのように弾むダイナミックな開閉 |
| | `"ZoomFade"` | 奥行きのあるズームイン／アウト |
| | `"Fold"` | 縦方向にアコーディオン展開／折りたたみ |
| **TabAnim** | `"Cascade"` | カードが順番にポップインする時間差演出（デフォルト） |
| | `"SlideUp"` | 下からスッと滑り上がる入場 |
| | `"SlideLeft"` | 右から横スライドイン |
| | `"Zoom"` | ページ全体のズームイン |

---

## テーマカラー一覧

`Wintrium.Themes` に定義されているプリセット名、または任意の `Color3` を指定できます。

| テーマ名 | RGB |
| :--- | :--- |
| `"Wintrium Blue"` | `Color3.fromRGB(88, 130, 255)` |
| `"Cyber Violet"` | `Color3.fromRGB(156, 108, 255)` |
| `"Emerald"` | `Color3.fromRGB(52, 211, 153)` |
| `"Crimson"` | `Color3.fromRGB(244, 63, 94)` |
| `"Amber Gold"` | `Color3.fromRGB(245, 158, 11)` |
| `"Cyan Pulse"` | `Color3.fromRGB(34, 211, 238)` |
| `"Silver"` | `Color3.fromRGB(212, 212, 224)` |

---

## 内蔵 Lucide アイコン一覧

`Icon` オプションには以下の名前（大文字小文字不問）のほか、任意の `"rbxassetid://..."` や数値IDを直接指定できます。

<details>
<summary>内蔵アイコン全49種を表示（クリックで展開）</summary>

| カテゴリ | アイコン名 |
| :--- | :--- |
| **ナビ・UI** | `brand`, `home`, `settings`, `settings-2`, `search`, `x`, `minus`, `plus`, `chevron-down`, `layers`, `sliders`, `sliders-horizontal` |
| **アクション・状態** | `bell`, `check`, `check-circle`, `info`, `alert-circle`, `alert-triangle`, `shield`, `shield-alert`, `power`, `rotate-ccw`, `save`, `copy` |
| **ゲーム・機能** | `swords`, `sword`, `crosshair`, `wind`, `eye`, `camera`, `gauge`, `activity`, `cpu`, `clock`, `wrench` |
| **編集・その他** | `user`, `palette`, `keyboard`, `mouse`, `headphones`, `edit`, `edit-2`, `star`, `heart`, `hash`, `sun`, `moon`, `terminal`, `globe` |

</details>
