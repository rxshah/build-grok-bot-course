# Build Grok Bot course

Build Grok Bot course is the skill a tutorial bot loads when it creates or rebuilds its Grok Bot course from the official guides. It reads the public guide index, sorts each guide into a level, and writes one lesson per guide with key concepts, the steps the guide actually states, a hands-on exercise, a check question, and the source.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/build-grok-bot-course` into the agent's skills folder.

## What it does

The skill lays the course out in levels: Getting Started, 101, 201, and 301. Exercises stay usage-light: any routine an exercise creates starts paused or infrequent. It then teaches one lesson at a time, in order, and saves the current lesson so the next session picks up where it left off.

The curriculum is written to the tutorial bot's own file. If the owner keeps a master copy in cloud storage, that copy is updated in the same run.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
