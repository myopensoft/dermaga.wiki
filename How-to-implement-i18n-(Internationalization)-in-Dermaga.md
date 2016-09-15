### Preliminary Steps
1. Always write your labels with ```Yii::t()``` for example, ```Yii::t('app', 'ID')```
2. Remember to tick **Enable I18N** when generating Model using Gii

### Enabling Translation
1. Generate I18n configuration file

While in the codebase root (example: myproject folder)
```
./yii message/config @app/config/i18n.php
```

2. Customized the ```sourcePath``` and ```messagePath```
```
'sourcePath' => '@app',
'messagePath' => '@app/messages',
```