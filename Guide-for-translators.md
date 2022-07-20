If you are interested in helping translate Rallly to other languages, please read this guide first.

## Before volunteering

A few things you should know:

* Every additional language comes with some overhead so for a language to be added there needs to be enough demand for it and enough community support to keep the app translated into that language. Currently, there is a demand for the app to be translated into the following languages: 
  * 🇫🇷 French
  * 🇪🇸 Spanish
  * 🇩🇪 German
  * 🇮🇹 Italian
* If you would like to see Rallly translated to other languages join our [discord](https://discord.gg/m5UFXavc2C) or send an email to [luke@rallly.co](mailto:luke@rallly.co)
* Translations will be done through [crowdin](https://crowdin.com). You will need to create an account to submit translations.
* This project is actively developed and that means that translations will need to be added and updated regularly. Though it is not required or expected, translators who can contribute regularly would be preferred. 

## Becoming a translator

To begin you will need to create a crowdin account and join the project here: https://crwd.in/rallly 

It would be great as well if you can join our [discord chat](https://discord.gg/m5UFXavc2C) so we can collaborate better. Please make yourself known as a translator to be given access to the translator channel.

## When translating

Please try to adhere to these rules to get the best results:

### Punctuation

Pay close attention to how phrases are punctuated where applicable. 

```
Name:
```

If a sentence ends with a period (.) or a colon (:), you will want to include that in your translation.

```
❌ Nombre
✅ Nombre:
```

### Variables

Some translations contain variables. They look like this:

```
Hi {{name}}, welcome back!
```

Variables should not be translated.

```
❌ Salut {{nom}}, bienvenue!
✅ Salut {{name}}, bienvenue!
```

### Tags

Some translations contain tags. They look like this:

```
Go to <a>page</a>
```

Tags can be used to create a hyperlink or change the appearance of some text (ex. bold, italics etc…). The tags should remain wrapped around the same content and should not be translated. The contents between the tags should be translated (unless they are a [variable](#variables)).

```
❌ Gehen Sie zur Seite
❌ <a>Gehen Sie zur Seite</a>
❌ Gehen Sie zur <ä>Seite</ä>
✅ Gehen Sie zur <a>Seite</a>
```

### Not sure? Ask!

Some translations can be tricky without any context. If you're uncertain about something, please ask in the [discord chat](https://discord.gg/m5UFXavc2C).