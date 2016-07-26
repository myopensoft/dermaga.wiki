You can use the included CKEditor for WYSIWYG element in your form. File browsing/uploading can be enabled by using ELFinder together with CKEditor.

**Steps to follow:**

Step 1. Ensure that both CKEditor & ElFinder are included in the composer.json under "require" part of the file. 
```
"mihaildev/yii2-ckeditor": "*",
"mihaildev/yii2-elfinder": "*",
```

Step 2. Add the following to main configuration file (example: backend/config/main.php in same level as 'components' and 'params')
```
'controllerMap' => [
    'elfinder' => [
        'class' => 'mihaildev\elfinder\Controller',
        'access' => ['@'],
        'disabledCommands' => ['netmount'],
        'roots' => [
            [
                'baseUrl'=>'@web',
                'basePath'=>'@webroot',
                'path' => 'files',
                'name' => 'Files'
            ],
        ],
    ]
],
```

Step 3. In your view file, at the top must have these 2 use:
```
use mihaildev\ckeditor\CKEditor;
use mihaildev\elfinder\ElFinder;
```

Step 4. Use CKEditor in your view using ActiveForm
```
<?= $form->field($model, 'content')->widget(CKEditor::className(),[
    'editorOptions' => ElFinder::ckeditorOptions('elfinder',[
        'preset' => 'standard', // basic, standard, full
        'inline' => false,
    ]),
]); ?>
```

That's it! After all 4 steps are done you can replicate part 4 for other elements / views. The config part only need to be done ONE time only.
