### Presented by Dale Alleshouse

> Feel free to skip this section. The intent is to point out the somewhat
> capricious nature of the JS community. It should not be interrupted as a
> condemnation.  The speed at which the community iterates has many positive
> effects. Furthermore, the timeline is largely apocryphal.

A bit of history based on personal observation:

Sequence of Events:
- `React` has no mechanism for handling state
- Flux pattern (popular in desktop dev) rises to prominence
- Community declares flux boilerplate code tiresome, irksome even
- `Redux` implements Flux: WOO HOO! A framework that implements flux without the
    boilerplate. All of our dreams are manifest!
- `React` creates `Component State API`
- Community rejects `Component State API` because it's not "functional" and has a
    "prop drilling" problem.
- The `Redux` panacea start to crumble as community feels pain due to complexity
    and opacity.
- Factions in the community start to coalesce around new solutions such as
    `MobX`
- `React` implements `Context API`
- Factions in the community start proselytizing: "hey, maybe inherit `React`
    state management this isn't so bad..."
- Community says, "if `React` state management isn't so bad, we should create
    another framework" - and thus `Unstated` was born.

There has been much churn concerning best practices in this domain. Following
"standards" (using the term loosely) today does not shield against the future.
The JS world is fickle, we shouldn't be...

> #### Moral of this Story:
> Telling a developer that there is an existing mechanism for dealing with a
> challenge is like telling a musician that there is already a song about love.

[[Next|Experimentation and Research]]
