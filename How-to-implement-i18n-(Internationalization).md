### Preliminary Steps
* Ensure you have set @approot alias in common/config/main.php
```
Yii::setAlias('@approot', realpath(dirname(__FILE__).'/../../'));
```
If not, add the above code before ```return [``` line.

* Always write your labels with ```Yii::t()``` for example, ```Yii::t('app', 'ID')```
* Remember to tick **Enable I18N** when generating Model using Gii
* Set default language in common/config/main.php before ```component``` array
```
'language'=>'en',
```

### Enabling Translation
* Generate I18n configuration file

While in the codebase root (example: myproject folder)
```
./yii message/config @common/config/i18n.php
```

* Customized the ```sourcePath``` and ```messagePath```
```
'sourcePath' => '@approot',
'messagePath' => '@approot/messages',
```

* Add a language to translate to (can be more than one)
```
'languages' => ['my'],
```

### Extracting messages to translate
* Run the following in codebase root
```
./yii message/extract @common/config/i18n.php
```

### Translate messages
Once you completed the steps above, you would have 2 files in myproject/messages/my folder:
1. app.php
2. yii.php

