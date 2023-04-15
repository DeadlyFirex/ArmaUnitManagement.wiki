This page guides you on how, and where to configure the form function, what it does, and how.

## Features
- Retrieve Google Forms
- Export JSON files
- Discord channel integration

## Configuration
The Google Forms integration is configurable in the `config.json` file found in the project root. To enable the function, the `enable` parameter has to be set to `true`.

An example configuration can be found below.

```JS
"forms": {
    "enabled": true, // Boolean value, if set to false, the module will not activate.
    "form_id": "1FAIpQLSeI8_vYyaJgM7SJM4Y9AWfLq", // Form identifier.
    "counter": "../counter", // Path to counter file.
    "refresh": 30, // How often the module will fetch the responses from Google, in seconds.
    "links": { // Avoid editing the links below, they are URLs that point to the correct API, do not edit unless you know what you are doing.
      "discovery": "https://forms.googleapis.com/$discovery/rest?version=v1",
      "scope": "https://www.googleapis.com/auth/forms.responses.readonly",
      "scope_meta": "https://www.googleapis.com/auth/forms.body.readonly"
    }
```

## Quickstart
> *This guide is assuming you have setup an application, have edit access to the Google Form and read the official guide, [here](https://developers.google.com/forms/api/guides) and [here](https://developers.google.com/workspace/guides/get-started) from Google.*

To enable the module, first you'll first have to manually run the `meta.py` file to fetch the meta file from Google, which gives the application information on how to read responses, and what the form questions are.

The (raw) file fetched from Google will be viewable in the `output/` folder, where you'll have to manually edit this file according to the `meta-example.json` example. For more information, visit the following page.

#### Finding the form_id
To find your Forms identifier, visit the edit link of your form, and copy the identifier as shows in the following example; `https://docs.google.com/forms/d/14piHUZRPa9Bst_eua2MjnNGYuf1uPaSBSIfMWrDhdug/edit`
The identifier in this example is `14piHUZRPa9Bst_eua2MjnNGYuf1uPaSBSIfMWrDhdug`, between the `/d/` and the `/edit`.

## Dependencies
The module is reliant on the `bot` module to be enabled. \
Dependent files are found below, more information on color codes and dependencies can be found here.
- 🔴 `config.json` - Configuration for the module.
- 🔴 `utilities/fetch.py` - Script used to fetch and parse data.
- 🟠 `utilities/meta.py` - Script used to fetch meta data.
- 🟡 `bot.py` - Module is mainly implemented here.

#### Generated files
- 🔴 `data/meta.json` - File contains the parsed responses used.
- 🔴 `data/responses.json` - File containing info about the form.
- 🔴 `input/credentials.json` - File contains credentials used to authenticate as your application.
- 🔴 `input/token.json` - File contains token used to authenticate.

## Output
The data retrieved and used by this module can be found under the `data/` folder in the project's root. The files under this folder are parsed, and differ in format, use this as see fit.
- `responses.json` - This file contains the parsed responses.
- `meta.json` - This file contains data about the form itself and it's questions.

The raw files can be found under the `output/` folder.
Be aware that even though the files have a `.bin` extension, they are in JSON format, and are otherwise indistinguishable. 
- `responses.bin` - Raw file, contains raw responses from Google.
- `meta.bin` - Raw file, contains info about the form, directly obtained from Google

For more information regarding the format the datafiles are in, check the following page.

## Discord
Currently, the Discord integration is the only use for the Forms integration, and as such, the forms integration only activates when the bot module is enabled.

The module will periodically refresh the responses from Google depending on the interval set in the configuration, and will post a message to the channel id, found in the `bot` configuration when a new response is found.

The bot can also manually fetch responses, for more information about the Discord application itself and it's commands, visit it's documentation.


## Troubleshooting

#### Authentication issues
Ensure that your credentials are valid.

#### The bot does not send a message
Try using `/refresh_responses` to manually refresh the responses, if the bot still fails to respond to new responses sent in to the form, you can try manually fetching one using `/get_response_by_count 0`, which should return you the first response. If no responses are returned, ensure the bot has message permissions, and embed permissions aswell.

If all fails, ensure there is atleast one response present within the form.
