## Adding JavaScript File
In the view file where you want to add the JavaScript(js) file example: `views/site/index.php`
 
    `$this->registerJsFile('@web/js/idle-timer.js', ['depends' => [\yii\web\JqueryAsset::className()]]);`

The option "depends" will include this js file after the default JQuery assets of Yii. This is important if the js file you are adding is dependent on jQuery.

## Adding JavaScript Code
Similarly, you can add JavaScript codes by adding the codes like the following:

    `$script = <<< EOD`
    `$("#test-click").click(function(){`
        `alert('Test!');`
    `});`
    `EOD;`
    `$this->registerJs($script, yii\web\View::POS_END, 'alert-test');`

