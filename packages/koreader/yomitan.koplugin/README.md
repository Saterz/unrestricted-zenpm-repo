# Overview

KOReader dictionary lookups with the japanese plugin take are glacially
slow. This plugin replaces local dictionary lookups with querying a remote
Yomitan instance. With this plugin, lookups are quite speedy. It is an open
question whether power draw is increased.

This is a quick and dirty hack. Expect instability.

![Term](./media/lookup1.png)
![Term list](./media/lookup2.png)

# Implementation

Japanese plugin lookups are slow because two dictionary lookups are
required per highlight. The first lookup happens in
Japanese:onWordSelection to expand the highlight. The second lookup occurs
during construction of the dictionary widget. On some devices, it takes ~2
seconds for the dictionary window to appear.

Our plugin functions by:

1. Registering itself as a language support plugin in order to expand all
   text selections to 20 characters. This is done because we are relying on
   Yomitan to do the segmentation for us.

2. Patching ReaderDictionary:onLookupWord to use our custom Yomitan lookup.

# Usage

The japanese plugin must be disabled because it conflicts with our plugin.

This plugin expects the Yomitan API to be found at
'http://127.0.0.1:19633'. See https://github.com/yomidevs/yomitan-api for
setup instructions. One might achieve this by SSH tunneling from the
Yomitan machine to the E-reader:

```sh
ssh root@KOREADER-IP -o TCPKeepAlive=no -p 2222 -R 19633:127.0.0.1:19633 -N
```

SSH is used in such a manner to avoid exposing the Yomitan API to the
network. It is not clear whether the API is hardneded against untrusted
input. Furthermore, SSH adds a layer of encryption to our otherwise plain
HTTP lookups. TCP keepalive is disabled to prevent the SSH connection from
breaking when the E-reader sleeps.

# Further work

- Is there any way to avoid HTML in definitions?

Even if plaintext dictionaries are used in Yomitan, the API will still
return HTML-stylized definitions. This is undesirable as the highlighting
of text within a HtmlBoxWidget is quite difficult. Avoiding HTML might also
reduce overall power consumtion.

- Does this plugin increase power consumption?

This is difficult to assess. On one hand we save power by avoiding
intensive sdcv lookups but on the other hand we need to send much data over
Wi-Fi. A method of measuring power draw would be desirable.

- Creating Anki Cards from KOReader

The major roadblock is audio. The Yomitan API is able to supply term audio
data but it would mean that the audio has to roundtrip via our E-reader.
Such a setup would be quite silly. Instead, it would be desirable for the
API to have an endpoint to add Anki cards (related:
https://github.com/yomidevs/yomitan-api/issues/30).

- Would compressing the Yomitan API responses increase efficient?

Yomitan API results can be tens of thousands of KB large. Compression would
greatly shrink that down. But is there any point to this? Do we save any
power by sending less data over Wi-Fi but consuming more CPU to decode?

- Could sdcv simply be optimized?

Is there any way to improve the performance of sdcv to the point that it is
no longer painful to use? One would expect that sdcv is already optimized
to death but it's hard to say if that is actually the case.

# Credits

The code for this plugin is almost entirely based on the KOReader Wikipedia
reader. Much code was lifted from the below files:

- frontend/ui/widget/dictquicklookup.lua

- frontend/apps/reader/modules/readerwikipedia.lua

- frontend/apps/reader/modules/readerdictionary.lua

- frontend/ui/wikipedia.lua

- plugins/vocabbuilder.koplugin

- plugins/japanese.koplugin

The below plugin proved a useful as a reference during development:

- https://github.com/kristianpennacchia/wordreference.koplugin
