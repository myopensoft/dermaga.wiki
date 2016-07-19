## Adding JavaScript file on main layout

If you look in dermaga's backend main layout page (backend/views/layout/main.php) you'll find these lines (near line number 25):

     dmstr\web\AdminLteAsset::register($this);
     common\assets\DmgAsset::register($this);

The first line refer to the assets to be registered on the page from the AdminLTE theme. The second line, DMGAsset is a customized assets for AdminLTE plugins specifically made for dermaga.

Therefore, if you needed to add multiple files (example, a jQuery plugins etc) you can follow the way dermaga load the AdminLTE plugins. Use the following steps to add your own asset.

1. Add an asset file in common/assets folder, for example: MyAsset.php

2. Add the codes to the asset file (example to be used in backend layout):
    
     `<?php`

     `namespace common\assets;`

     `use yii\web\AssetBundle;`

     `class MyAsset extends AssetBundle`
     `{`
         `public $sourcePath = '@web/admin/js';`
         `public $css = [`
             `'myplugin/myplugin.css'`
         `];`
         `public $js = [`
             `'myplugin/myplugin.min.js'`
         `];`
         `public $depends = [`
             `'rmrevin\yii\fontawesome\AssetBundle',`
             `'yii\web\YiiAsset',`
             `'yii\bootstrap\BootstrapAsset',`
             `'yii\bootstrap\BootstrapPluginAsset',`
         `];`
     `}`

3. Once completed, just add the line similar to DMGAsset to the main layout
    
     `dmstr\web\AdminLteAsset::register($this);`
     `common\assets\DmgAsset::register($this);`
     `common\assets\MyAsset::register($this);`