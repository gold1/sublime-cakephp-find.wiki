sublime-cakephp-find
==================
CakePHPのファイル移動が楽になるプラグインです。

## 動作環境
- Sublime Text 2.x
- CakePHP ver.1.3.x or ver.2.x


## インストール
#### OSX

    $ cd ~/Library/Application\ Support/Sublime\ Text\ 2/Packages/
    $ git clone git://github.com/gold1/sublime-cakephp-find.git

#### Linux (Ubuntu like distros)

    $ cd ~/.config/sublime-text-2/Packages/
    $ git clone git://github.com/gold1/sublime-cakephp-find.git

#### Windows 7:

    Copy the directory to: "C:\Users\<username>\AppData\Roaming\Sublime Text 2\Packages"

#### Windows XP:

    Copy the directory to: "C:\Documents and Settings\<username>\Application Data\Sublime Text 2\Packages"

## セットアップ（Version >= 0.8.64）

######  App::build フォルダの追加

App::build() で指定したフォルダ（のうち Model, Behavior, Datasource, Controller, Component, Auth, Auth, Helper, Lib, Vendor）を検索対象に含めることができます。

- サンプル

```linux
C:\www\html\cakephp\app\   : app
C:\www\mylib\cake2\Model\***.php  : app の外にあるモデルクラスのフォルダ
```

```php
App::build(array(
    'Lib' => array('../../../mylib/cake2/Model/'),
));
```

`C:\www\html\cakephp\app\.cake` に記述してください。
```json
{"build_path":{"libs":"..\/..\/..\/mylib\/cake2\/Model\/"}}
```


######  コアフォルダの移動

もし、"lib/Cake" のディレクトリがデフォルトの位置にない場合は、設定ファイルにパスを記述することで "lib/Cake" の中も検索可能になります。

- サンプル

```linux
C:\www\html\cakephp\app\         : app
C:\www\cakephp\2.3.9\lib\Cake\   : cake
```

`C:\www\html\cakephp\app\.cake` に記述してください。
```json
{"cake":"C:/www/html/cakephp/2.3.9/lib/Cake/"}
```
or
```json
{"cake":"../../../cakephp/2.3.9/lib/Cake/"}
```

## セットアップ（Version <= 0.8.61）
もし、"lib/Cake" のディレクトリがデフォルトの位置にない場合は、設定ファイルにパスを記述することで "lib/Cake" の中も検索可能になります。

- サンプル

```linux
/home/www/html/cakephp/app/         : app
              /other_cakephp/app/   : app
         /cakephp/2.3.9/lib/Cake/   : cake
```

`/Sublime Text 2/Packages/User/Preferences.sublime-settings` に記述してください。
```json
    "sublime_cakephp_find":
    {
        "project_path":
        [
            {
                "app": "/home/www/html/cakephp/app/",
                "cake": "/home/www/cakephp/2.3.9/lib/Cake/"
            },
            {
                "app": "/home/www/html/other_cakephp/app/",
                "cake": "/home/www/cakephp/2.3.9/lib/Cake/"
            }
        ]
    }
```

## ファイル切り替え
対応するファイルに切り替わります。

| コマンド | ファイル | Function |
| --- | --- | --- |
| `ctrl + shift + c`, `c` | controller | cake_switch_to_controller |
| `ctrl + shift + c`, `v` | view | cake_switch_to_view |
| `ctrl + shift + c`, `m` | model | cake_switch_to_model |
| `ctrl + shift + c`, `t` | test | cake_switch_to_test |

#### 例
```php
<?php
//app/Controller/SamplesController.php
class SamplesController extends Controller {

                       // - 
    function index() { // | 
                       // | この範囲で command(V) -> app/View/Samples/index.ctp
                       // | 
    }                  // | 
                       // - 

    // ファイルのどこでも command(M) -> app/Model/Sample.php

    // ファイルのどこでも command(T) -> app/Test/Case/Controller/SamplesControllerTest.php
?>
```
```php
<?php
//app/View/Samples/index.ctp

// ファイルのどこでも command(C) -> app/Controller/SamplesController.php : function index()
?>
```

## ディレクトリを開く
パネルを開いてファイルを選択できます。

| コマンド | ディレクトリ | Function | 
| --- | --- | --- |
| `ctrl + shift + c`, `ctrl + d` | 現在のディレクトリ |cake_show_directory_list | 
| `ctrl + shift + c`, `ctrl + c` | controller |cake_show_controller_list | 
| `ctrl + shift + c`, `ctrl + m` | model |cake_show_model_list | 
| `ctrl + shift + c`, `ctrl + v` | vendor |cake_show_vendor_list | 
| `ctrl + shift + c`, `ctrl + o` | component |cake_show_component_list | 
| `ctrl + shift + c`, `ctrl + b` | behavior |cake_show_behavior_list | 
| `ctrl + shift + c`, `ctrl + h` | helper |cake_show_helper_list | 
| `ctrl + shift + c`, `ctrl + l` | lib |cake_show_lib_list | 
| `ctrl + shift + c`, `ctrl + shift + l` | layout |cake_show_layout_list | 
| `ctrl + shift + c`, `ctrl + shift + v` | view |cake_show_view_list | 
| `ctrl + shift + c`, `ctrl + s` | css |cake_show_css_list | 
| `ctrl + shift + c`, `ctrl + j` | javascript |cake_show_javascript_list | 
| `ctrl + shift + c`, `ctrl + e` | element |cake_show_element_list | 
| `ctrl + shift + c`, `ctrl + g` | config |cake_show_config_list | 
| `ctrl + shift + c`, `ctrl + p` | plugin |cake_show_plugin_list | 
| `ctrl + shift + c`, `ctrl + t` | test |cake_show_test_list | 
| `ctrl + shift + c`, `ctrl + f` | fixture |cake_show_fixture_list | 

#### 例
Controller のディレクトリ

![controller](https://raw.github.com/gold1/sublime-cakephp-find/master/docs/0001.png)

#### フォルダを開く
現在編集しているファイルのあるフォルダを開きます。

| コマンド | フォルダ |Function | 
| --- | --- | --- |
| `ctrl + shift + c`, `s`, `f` | 現在のフォルダ |cake_open_folder | 

## Grep 検索
- Sublime Text の Grep 検索のラッパーです。
- tmp フォルダやいくつかの拡張子ファイルを除外してくれます。

| コマンド | Function | 
| --- | --- |
| `ctrl + shift + c`, `s`, `g` | cake_grep | 

#### 例
![grep](https://raw.github.com/gold1/sublime-cakephp-find/master/docs/0002.png)

"Where" に追記したり、元から記述されている文字列を削除できます。

設定ファイルに記述してください。  
`/Sublime Text 2/Packages/User/Preferences.sublime-settings`
```json
    "sublime_cakephp_find":
    {
        "grep_exclude_list": ["*.sh", "*.md"],
        "grep_include_list": [""]
    }
```

## ファイルを探す
マウスのカーソルが指す場所からファイルを推測して開きます。

| コマンド | Function |
| --- | --- |
| `ctrl + shift + c`, `f` | cake_find |

### 例

```php
<?php
    //app/Controller/SamplesController.php
    
    public $components = array("Auth");
                             //|----| : Auth の上でコマンド -> AuthComponent
                             
    public $helpers = array("Post"); // app/View/Helper/PostHelper.php
                          //|----| : Post の上でコマンド -> PostHelper

    public function index() {
        
        // 下の行でコマンド -> AuthComponent::allow()
        $this->Auth->allow('index');
        
        // 下の行でコマンド -> AuthComponent::$loginRedirect
        $this->Auth->loginRedirect = null;
    }
?>
```

| 文字列 | 対応するファイル |
| --- | --- |
| **Config/routes.php** | &nbsp; |
| array('controller' => 'books', 'action' => 'post') | app/Controller/BooksController.php : post() |
| **Controller** | &nbsp; |
| public $layout = 'default'; or $this->layout = 'default'; | app/View/Layouts/default.ctp |
| $this->render('index'); | app/View/Samples/index.ctp |
| $this->redirect('/Samples/index'); | function index() |
| **View** | &nbsp; |
| $this->element("photo"); | app/View/Elements/photo.ctp |
| $this->Html->script("popup"); | app/webroot/js/popup.js |
| $this->Html->css("font"); | app/webroot/css/font.css |
| $this->Html->image("cake.power.gif"); | open "app/webroot/img/cake.power.gif" |
| $this->assign("side"), start("side"), prepend("side"), append("side") | app/View/****.ctp : $this->fetch("side") |
| $this->fetch("side") | app/View/****.ctp : $this->assign("side"), start("side"), prepend("side"), append("side") |
| &lt;span class="notice"&gt;&lt;/span&gt; | find app/webroot/css/* and open file |
| &lt;div id="footer"&gt;&lt;/div&gt; | find app/webroot/css/* and open file |
| **Css** | &nbsp; |
| background: #003d4c url('../img/cake.icon.png'); | open "app/webroot/img/cake.icon.png" |
| **どこでも** | &nbsp; |
| App::import('Lib', 'Libr'); | app/Lib/Libr.php |
| App::uses('TimedBehavior', 'DebugKit.Model/Behavior'); | app/Plugin/DebugKit/Model/Behavior/TimedBehavior.php |
| use Cake\Utility\CakeTime; // 名前空間 | lib/Cake/Utility/CakeTime.php |
| require or include APP . 'Config' . DS . 'routes.php'; | app/Config/routes.php |
| $this->privateFunc(); | function privateFunc() |
| $this->log("message"); | lib/Cake/Core/Object.php : log() |
| self::CONST_K | const CONST_K = 'K'; |
| static::$static_k | public static $static_k = 'k'; |
| $this->Auth->allow('*'); | lib/Cake/Controller/Component/AuthComponent.php : allow() |
| CakeTime::timezone(); | lib/Cake/Utility/CakeTime.php : listTimezones() |
| CakeTime::$wordFormat | lib/Cake/Utility/CakeTime.php : $wordFormat |
| "Auth" | lib/Cake/Controller/Component/AuthComponent.php |
| $time = new CakeTime(); // 下に続く | lib/Cake/Utility/CakeTime.php |
| $time->listTimezones(); | lib/Cake/Utility/CakeTime.php : listTimezones() |
| $Email->template('default'); | app/View/Emails/text/default.ctp |
| 'datasource' => 'Database/Mysql' | lib/Cake/Model/Datasource/Database/Mysql.php |
| Configure::load('setting'); | app/Config/setting.php |
| Configure::read('db.default'); | app/Config/*****.php (*1) |
| $fixtures = array('app.comment'); | app/Test/Fixture/CommentFixture.php |
| __("Hello!"); | app/Locale/eng/LC_MESSAGES/default.po |

- *1  
最初に、"app/Config/core.php"、"app/Config/bootstrap.php"、もしくは現在のファイルから `Configure::load("sample")` を検索します。もし、load する対象のファイル "app/Config/sample.php" が見つかったら、その中の "db.default" の値を探します。

## テスト実行
コマンドからテストをしたい人はこちらのプラグインがお勧めです。

- [jwindmuller / SublimeCake](https://github.com/jwindmuller/SublimeCake)

## ライセンス
BSD ライセンス

## バージョン

#### 0.8.x

## 謝辞
開発にあたり、ソースや動作を参考にさせて頂きました。ありがとうございます。

- [bermi](https://github.com/bermi) / [Python-Inflector
](https://github.com/bermi/Python-Inflector)
- [violetyk](https://github.com/violetyk) / [cake.vim](https://github.com/violetyk/cake.vim)
- [k1LoW](https://github.com/k1LoW) / [emacs-cake2](https://github.com/k1LoW/emacs-cake2)

