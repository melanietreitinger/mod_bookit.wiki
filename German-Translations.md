The German translations are in the file `lang/de/mod_bookit.php`

There is a list with entries which look like this:
`$string['pluginname'] = 'BookIt';`

The part in the square brackets (here: 'pluginname') is called _identifier_.

💡 To translate you need to find the identifier in the English language file and **copy the line to the German language file**, then translate the text.

The identifier remains in English.

❗ All identifiers need to be in an _exact_ alphabetic order.

![grafik](https://github.com/user-attachments/assets/2115092f-582b-4568-b20d-378284fcc2bd)

> [!TIP]
> ![grafik](https://github.com/user-attachments/assets/bff23934-f6cc-4e40-a307-38a9192b2c66)
>
> Strings which need to be translated are marked by a comment `// ...@TODO: translate.`


> [!NOTE]
> If you are not familiar with `git` commands, you can just copy the German lang file, open the file in any text editor, translate the missing strings and then send the file to a developer!