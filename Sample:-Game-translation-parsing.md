Short demonstration of extracting a translation from a game file.

The API is designed to be similar to SourceMod's `SMCParser`.

```sourcepawn
#include <sourcemod>

#pragma semicolon 1
#include <stocksoup/textparse>

public void OnPluginStart() {
    // set up the parser and our callback
    TranslationFileParser tfp;
    tfp.Init();
    tfp.OnKeyValue = OnTranslationPair;
    
    // the file must be opened in binary mode
    // it's also recommended to set use_valve_fs to ensure it can be read even
    // if if is mounted from a different directory
    File f = OpenFile("resource/tf_english.txt", "rb", .use_valve_fs = true);
    tfp.ParseOpenUTF16File(f);
    delete f;
}

/**
 * Extract localizations.
 */
void OnTranslationPair(const char[] key, const char[] value) {
    if (StrEqual(key, "TF_SteelJaw_Desc")) {
        LogMessage("%s", value);
    }
}
```