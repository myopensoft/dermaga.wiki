## Changing Frontend Theme
In order to change theme, we need to add a theme folder with all necessary files. Example if we have a **jQuery** and **bootstrap** dependent theme with the following files:
```
mytheme/
   |__ css/
   |     |__ style.css
   |
   |__ js/
   |     |__ script.js
   |
   |__ img/
         |__ image1.png
         |__ image2.jpg
```

Create a new folder frontend/themes/, place the mytheme folder (with all the files) into that folder. Then create a new file in frontend/assets, MythemeAsset.php with the following codes:
```
<?php

namespace frontend\assets;

use yii\web\AssetBundle;

class MythemeAsset extends AssetBundle
{
    public $sourcePath = '@frontend/themes/mytheme';
    public $css = [
        'css/style.css',
    ];
    public $js = [
        'js/script.js'  
    ];
    public $depends = [
        'yii\web\YiiAsset',
        'yii\bootstrap\BootstrapAsset',
        'yii\bootstrap\BootstrapPluginAsset',
    ];
}
```
Then, you need to register these assets in the main-portal layout file, which is located in frontend/views/layouts/main-portal.php. Change the part for the default AppAsset with your new asset like so:
```
use frontend\assets\MythemeAsset;

MythemeAsset::register($this);
```
And then, you may change the other elements with your theme elements, classes etc.

Note that, in order to use any files in themes/mytheme folder you would need to go through the asset bundler. In your view file, define the asset directory like so:
```
$directoryAsset = Yii::$app->assetManager->getPublishedUrl('@frontend/themes/mytheme');
```
And then, you may use it, for example to use image1.png in the view file, like the following:
```
<?=Html:img($directoryAsset.'img/image1.png'); ?>
```