
## 5. Setting up your own Iglu server

If you want to define your own events and entities, you'll need to setup [Iglu] [iglu server].

1. Create your Iglu server using [this setup script] [iglu-setup-script]
2. Add the two bucket names (one for the schemas and one for the jsonpaths 

We recommend creating a Github repo for your schemas to live on, based on [this example event dictionary] [example-event-dictionary]. To do that:

1. Create a new Github repo called e.g. `my-company-name-event-dictionary`
2. Copy [this subfolder][event-dictionary-subfolder] into the new repo
3. Follow the instructions in the [README] to create and publish your own schemas


[event-dictionary-subfolder]: https://github.com/snowplow/snowplow-mini/tree/master/resources/event-dictionary
[example-event-dictionary-readme]: https://github.com/snowplow/snowplow-mini/blob/master/resources/event-dictionary/README.md
[iglu]: https://github.com/snowplow/iglu
[iglu-setup-script]: