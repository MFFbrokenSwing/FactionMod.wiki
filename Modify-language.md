The default language of the mod is the english, but you can translate the messages sent using the configuration file. The configuration file can be found at `[server-directory]/config/factionmod/configuration.json`. Open the file, it's a JSON file, you should have an object as root, then create a child object named `language`, like this : 

	{
		"language": {
		
		}
	}

Then just add the translations in this language object, link keys to their values : 

	{
		"language": {
			"key.of.language" : "The message which will be displayed"
		}
	}

The default language configuration can be found [here](https://github.com/MFFbrokenSwing/FactionModV2/blob/master/translations/english/configuration.json), every keys are listed. If you think that your translation is good enough to be shared, then create a PR to add it to the sources.

*More informations will be added in the future*