sublime-cakephp-find
==================
CakePHPのファイル移動が楽になるプラグインです。

## 動作環境

- Sublime Text 2.x, 3.x public beta
- CakePHP ver.1.3.x or ver.2.x

※ ST3 は未確認。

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

## Switch Command
- 対応するファイルに切り替わります。

| Command | Function |
| --- | --- |
| `ctrl + shift + c`, `c` | cake_switch_to_controller |
| `ctrl + shift + c`, `v` | cake_switch_to_view |
| `ctrl + shift + c`, `m` | cake_switch_to_model |
| `ctrl + shift + c`, `t` | cake_switch_to_test |

#### Example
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

```
```php
<?php
//app/View/Samples/index.ctp

// ファイルのどこでも command(C) -> app/Controller/SamplesController.php : function index()

```

## Find file

- マウスのカーソルが指す場所からファイルを推測して開きます。

| Command | Function |
| --- | --- |
| `ctrl + shift + c`, `f` | cake_find |

```php
<?php
//app/Controller/SamplesController.php
class SamplesController extends Controller {

                             //|----| : Post の上でコマンド -> PostComponent
    public $components = array('Post'); // app/Controller/Component/PostComponent.php
                             
    // 下の行でコマンド -> app/View/Layouts/default.ctp
    public $layout = 'default';

    private function init() {
        //|--------| : CakeTime の上でコマンド -> lib/Cake/Utility/CakeTime.php
    	// CakeTime
    }
    
    public function index() {
        
        // 下の行でコマンド -> app/Vendor/flickr/flickr.php
        App::import('Vendor', 'flickr/flickr');
        
      //|-----------------| この行でコマンド -> AuthComponent::allow()
        $this->Auth->allow('index');
        
      //|-------------------------| この行でコマンド -> AuthComponent::$loginRedirect
        $this->Auth->loginRedirect = null;
        
        // 下の行でコマンド -> app/View/Samples/index.ctp
        $this->render('index', 'default');
      
        $time = new CakeTime();
        // 下の行でコマンド -> CakeTime::timezone()
        $time->timezone();
        // 下の行でコマンド -> CakeTime::timezone()
        CakeTime::timezone();
      
        // 下の行でコマンド -> function init()
        $this->init();
        
        // 下の行でコマンド ->  function index
        $this->redirect('/Samples/index');
    }
```
```php
<?php
//app/View/Samples/index.ctp

// 下の行でコマンド -> app/View/Elements/photo.ctp
$this->element("photo");

// 下の行でコマンド -> app/webroot/js/popup.js
$this->Html->script("popup");

// 下の行でコマンド -> app/webroot/css/font.css
$this->Html->css("font");

// 下の行でコマンド -> 画像が開く app/webroot/img/cake.power.gif
$this->Html->image("cake.power.gif");
?>

     <!--   |------| notice の上でコマンド -> app/webroot/cake.generic.css  -->
<span class="notice"></span>

 <!--   |------| : footer の上でコマンド -> app/webroot/cake.generic.css  -->
<div id="footer"></div>

```
```css
/* app/webroot/css/font.css */

/* 下の行でコマンド -> 画像が開く app/webroot/img/cake.icon.png */
background: #003d4c url('../img/cake.icon.png') no-repeat left;

```

## Open directory
- パネルを開いてファイルを選択できます。

| Command | Function | Directory |
| --- | --- | --- |
| `ctrl + shift + c`, `ctrl + d` | cake_show_directory_list | current directory |
| `ctrl + shift + c`, `ctrl + c` | cake_show_controller_list | controller |
| `ctrl + shift + c`, `ctrl + m` | cake_show_model_list | model |
| `ctrl + shift + c`, `ctrl + v` | cake_show_view_list | view |
| `ctrl + shift + c`, `ctrl + o` | cake_show_component_list | component |
| `ctrl + shift + c`, `ctrl + b` | cake_show_behavior_list | behavior |
| `ctrl + shift + c`, `ctrl + h` | cake_show_helper_list | helper |
| `ctrl + shift + c`, `ctrl + l` | cake_show_lib_list | lib |
| `ctrl + shift + c`, `ctrl + y` | cake_show_layout_list | layout |
| `ctrl + shift + c`, `ctrl + s` | cake_show_css_list | css |
| `ctrl + shift + c`, `ctrl + j` | cake_show_javascript_list | javascript |
| `ctrl + shift + c`, `ctrl + e` | cake_show_element_list | element |
| `ctrl + shift + c`, `ctrl + g` | cake_show_config_list | config |
| `ctrl + shift + c`, `ctrl + p` | cake_show_plugin_list | plugin |
| `ctrl + shift + c`, `ctrl + t` | cake_show_test_list | test |


#### Example

- controller directory

![controller](https://raw.github.com/gold1/sublime-cakephp-find/master/docs/0001.png)

## 謝辞

開発にあたり、ソースや動作を参考にさせて頂きました。ありがとうございます。

- [violetyk](https://github.com/violetyk) / [cake.vim](https://github.com/violetyk/cake.vim)
- [k1LoW](https://github.com/k1LoW) / [emacs-cake2](https://github.com/k1LoW/emacs-cake2)


