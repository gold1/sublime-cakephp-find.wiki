SublimeCakePHPFind
==================
You can find out file and open easily.

## Requirements

- Sublime Text 2.x
- CakePHP ver.1.3.x or ver.2.x

## Installation
#### OSX

    $ cd ~/Library/Application\ Support/Sublime\ Text\ 2/Packages/
    $ git clone git://github.com/gold1/SublimeCakePHPFind.git

#### Linux (Ubuntu like distros)

    $ cd ~/.config/sublime-text-2/Packages/
    $ git clone git://github.com/gold1/SublimeCakePHPFind.git

#### Windows 7:

    Copy the directory to: "C:\Users\<username>\AppData\Roaming\Sublime Text 2\Packages"

#### Windows XP:

    Copy the directory to: "C:\Documents and Settings\<username>\Application Data\Sublime Text 2\Packages"

## Switch Command

| Command | Function |
| --- | --- |
| ctrl+shift+c - c | cake_switch_to_controller |
| ctrl+shift+c - m | cake_switch_to_view |
| ctrl+shift+c - v | cake_switch_to_model |

#### Example
```php
<?php
//app/Controller/SamplesController.php
class SamplesController extends Controller {

                       // - 
    function index() { // | 
                       // | : command(V) on index -> app/View/Samples/index.ctp
                       // | 
    }                  // | 
                       // - 

    // : command(M) -> app/Model/Sample.php

```
```php
<?php
//app/View/Samples/index.ctp

// : command(C) -> app/Controller/SamplesController.php : function index()

```

## File file

- A command to jump to file for the current word.

```php
<?php
    //app/Controller/SamplesController.php
    
    public $components = array("Auth");
                             //|----| : command on Auth -> AuthComponent
                             
    public $helpers = array("Post"); // app/View/Helper/PostHelper.php
                          //|----| : command on Post -> PostHelper

    public function index() {
        
        $this->Auth->allow('index');
      //|-----------------| : command on line -> AuthComponent::allow()
        
        $this->Auth->loginRedirect = null;
      //|-------------------------| : command on line -> AuthComponent::$loginRedirect
        
    }
```

- You can choose file from panel.






