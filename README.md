# FroxComposband HD 単体版（FroxComposband HD standalone edition）

[日本語](#日本語) | [English](#english)

---

## 日本語

英語のローグライク RPG FroxComposband を日本語にし、町・荒野・ダンジョンをポリゴンの立体で描く画面で遊ぶ派生版です。
[変愚蛮怒HD](https://github.com/higesho/hengband-hd2d)（13 本のゲームを同じ画面で遊べる版）から FroxComposband だけを取り出し、
見た目をボクセルからポリゴンへ作り直しました。英語の表示にも対応しています。

作者: Higesho

非公式の派生版です。FroxComposband の公式リポジトリ [Gliktch/froxcomposband](https://github.com/Gliktch/froxcomposband)
とは関係がありませんので、不具合があってもそちらには報告しないでください。

紹介ページ: <https://higesho.github.io/frox-hd2d-solo/>

### ダウンロード

- Windows（x64）: [FroxHD-solo-win.zip](https://github.com/higesho/frox-hd2d-solo/releases/latest/download/FroxHD-solo-win.zip)
- ソース: [FroxHD-solo-source.zip](https://github.com/higesho/frox-hd2d-solo/releases/latest/download/FroxHD-solo-source.zip)

### 遊び方

zip を展開して `HengbandHd2d.exe` を起動してください。FroxComposband の最初のメニューが出ます。

- 64 ビットの Windows と、OpenGL 4.6 が使えるグラフィックス（目安は GeForce GTX 1080 Ti 相当以上）
- Microsoft Visual C++ 再頒布可能パッケージ（x64）。入っていないと、ウィンドウが出る前に終了します
- ゲーム本体（コア）の exe は `cores\` の中にあります。画面側から起動される作りなので、単体では起動しません
- 画質は機能メニューで高・中・低の 3 段から選べます

### 元の FroxComposband からの変更点

- 日本語にしました（メッセージ・アイテム・怪物・ヘルプ。訳は `frox/lang/ja/`。配布物の `frox/lib-ja/` は `tools/frox/fc_build_ja_edit.py` と `fc_build_ja_help.py` が訳から作ります）
- 画面を新しく作り、7 つの町・荒野・ダンジョンをポリゴンの立体で描くようにしました（`hd2d/`）。影・昼夜・天候があります
- 画面とコアを別プロセスに分け、パイプで通信するようにしました（`frox/adapter/` `presentation/` `platform/`）
- 変愚蛮怒の曲と効果音を、場面に合わせて鳴らすようにしました（Windows 版）
- 新しいキャラクターの一部のオプションの初期値を変えました（売却あり・簡易自動破壊。Windows 版だけ）

### ソースと組み立て

ソースは Releases の `FroxHD-solo-source.zip` です。原作のソースは含めず、固定した版と、
原作との差分の定義（`tools/core_sources/recipes/`）から再構成します。

| 名前 | 取得元 | 固定のコミット |
| --- | --- | --- |
| `frox` | <https://github.com/Gliktch/froxcomposband>（FroxComposband 7.3.pipari.2） | `c7641efca8caf6069aa9a71a4b5c8547a64013be` |
| `hengband` | <https://github.com/hengband/hengband>（変愚蛮怒 3.0.2.7-Beta。コアが付属のライブラリのヘッダを使います） | `f6f7fd68fc5ccf585224f5d765bd00485b6bf6e3` |

1. 上の 2 つのリポジトリを `../roguelike-cores/upstream/<名前>/` に clone し、固定のコミットに合わせます
2. `python tools/core_sources/prepare.py` で、改変後のソースを `../roguelike-cores/build-sources/` に再構成します（全ファイルを SHA-256 で検証します）
3. Visual Studio の C++ 開発環境と [vcpkg](https://vcpkg.io/) を用意し、SDL2・SDL2_image・SDL2_ttf・OpenAL Soft を入れます
   （`sdl2-ttf` と `openal-soft` は `tools/vcpkg/triplets` のトリプレットを指定します）
4. `msbuild .\VisualStudio\Hengband.sln -t:HengbandHd2d;FroxCore -p:Configuration=Release -p:Platform=x64`

町・荒野・ダンジョンの形と材質（`assets/renewal/`）はソースに含めていません。配布物の `assets\renewal\` を使ってください。
配布物と同じ構成は `python tools/package/build_solo_package.py` で作れます。

### ライセンス

[LICENSE](LICENSE) と [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) をご覧ください。

- FroxComposband、画面、共通コード、アダプターは Moria/Angband 使用許諾です。非営利での配布は可能で、著作権表記と使用許諾文を含める必要があります
- 曲と効果音は変愚蛮怒の配布物のものです
- 町・荒野・ダンジョンの材質の画像の一部は [Poly Haven](https://polyhaven.com/) の素材（CC0）を縮めて使っています

### 謝辞

FroxComposband と、その元になった FrogComposband・PosChengband・Hengband・ZAngband・Angband・Moria の作者と貢献者の皆さんに感謝します。

---

## English

An unofficial derivative of FroxComposband, translated into Japanese, that draws towns, the wilderness and dungeons in 3D polygons.
It takes FroxComposband out of [Hengband HD](https://github.com/higesho/hengband-hd2d) (thirteen games on one screen)
and rebuilds the look with polygons instead of voxels. English is also supported.

Author: Higesho

This is not affiliated with the official [Gliktch/froxcomposband](https://github.com/Gliktch/froxcomposband) repository.
Please do not report problems there.

Page: <https://higesho.github.io/frox-hd2d-solo/>

### Download

- Windows (x64): [FroxHD-solo-win.zip](https://github.com/higesho/frox-hd2d-solo/releases/latest/download/FroxHD-solo-win.zip)
- Source: [FroxHD-solo-source.zip](https://github.com/higesho/frox-hd2d-solo/releases/latest/download/FroxHD-solo-source.zip)

### How to play

Extract the zip and run `HengbandHd2d.exe`. The FroxComposband title menu appears.

- 64-bit Windows and a graphics device that supports OpenGL 4.6 (a GeForce GTX 1080 Ti class GPU or better is recommended)
- Microsoft Visual C++ Redistributable (x64). Without it, the program exits before a window appears
- The game core executable is in `cores\`. It is started by the screen side and does not run on its own
- The feature menu offers three graphics quality levels (high, medium and low)

### Changes from the original FroxComposband

- A Japanese translation (messages, items, monsters and help; see `frox/lang/ja/`. `frox/lib-ja/` in the download is generated from it by `tools/frox/fc_build_ja_edit.py` and `fc_build_ja_help.py`)
- A new screen that draws the seven towns, the wilderness and dungeons in 3D polygons (`hd2d/`), with shadows, day and night, and weather
- The screen and the game core run as separate processes and talk over a pipe (`frox/adapter/` `presentation/` `platform/`)
- Hengband's music and sound effects play to match the scene (Windows)
- Some option defaults for new characters are changed (selling on, easy auto-destroy; Windows only)

### Source and building

The source is `FroxHD-solo-source.zip` in Releases. It does not contain the original source. The original is rebuilt
from the pinned upstream commits below and the change definitions in `tools/core_sources/recipes/`.

| Name | Upstream | Pinned commit |
| --- | --- | --- |
| `frox` | <https://github.com/Gliktch/froxcomposband> (FroxComposband 7.3.pipari.2) | `c7641efca8caf6069aa9a71a4b5c8547a64013be` |
| `hengband` | <https://github.com/hengband/hengband> (Hengband 3.0.2.7-Beta; the core uses headers of its bundled libraries) | `f6f7fd68fc5ccf585224f5d765bd00485b6bf6e3` |

1. Clone both repositories into `../roguelike-cores/upstream/<name>/` and check out the pinned commits
2. Run `python tools/core_sources/prepare.py` to rebuild the modified source into `../roguelike-cores/build-sources/` (every file is checked with SHA-256)
3. Install Visual Studio with C++ and [vcpkg](https://vcpkg.io/), then SDL2, SDL2_image, SDL2_ttf and OpenAL Soft
   (use the triplets in `tools/vcpkg/triplets` for `sdl2-ttf` and `openal-soft`)
4. `msbuild .\VisualStudio\Hengband.sln -t:HengbandHd2d;FroxCore -p:Configuration=Release -p:Platform=x64`

The meshes and materials for towns, the wilderness and dungeons (`assets/renewal/`) are not in the source. Use `assets\renewal\` from the download.
`python tools/package/build_solo_package.py` builds the same layout as the download.

### Licence

See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

- FroxComposband, the screen, the shared code and the adapters are under the Moria/Angband licence. Non-commercial redistribution is allowed with the copyright notice and the licence text
- The music and sound effects come from the Hengband distribution
- Some material textures for towns, the wilderness and dungeons are downscaled [Poly Haven](https://polyhaven.com/) assets (CC0)

### Acknowledgements

Thanks to the authors and contributors of FroxComposband and its ancestors FrogComposband, PosChengband, Hengband, ZAngband, Angband and Moria.
