We are aware that we have a strong international community, who communicate in multiple languages. It has been an ongoing discussion since the project inception of what our stance should be in regard to supporting this, and here is roughly where we stand:

1. From a technical standpoint adding translations isn't too difficult. We've already had good examples of best ways to do this in React from @darrylAlexander (e.g. i18next, react-translate) and created placeholder components which could be built upon.

2. Maintaining translations is much more difficult, usually requiring some sort of paid management service to keep in sync files which have and haven't been translated, as well as the manpower to constantly add/update and review (e.g. transifex, crowdin, phraseapp etc.).

3. A minimum viable solution would probably consist of a core set of buttons and messages that are translated and maintained for the 2-3 most requested languages from the community, with an open system put in place for anybody who would like to provide additional languages.

Doing any of these things only really makes sense once the platform is a bit more stable however, and so for now is on hold (so as not to derail core development). Feel free to read and/or add comments to the thread at:
https://github.com/OneArmyWorld/onearmy/issues/45

This thread will likely be reopened at a time when better placed to implement.