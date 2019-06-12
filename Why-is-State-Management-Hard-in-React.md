### Presented by Gordon Ledgard

Why is State Management a larger concern in `React` than in other UI frameworks?

At `React`'s inception:
- Was not a *framework*, it was a *library*
- Only addressed the *view* portion of the domain
- Proverbial "Freedom vs. Productivity" Debate

Existing solutions for Model and Intent:
- `React` state management features added ex post facto
    * `Component State API`
    * `Context API`
- Popular State Management solutions
    * `Redux`
    * `MobX State Tree`
    * `Unstated` (the new hotness)
    * Soooooo many more
- Which one is best?
    * As with most things, it's highly context dependant
- Which one's are bad?
    * None, they all have intended use cases
- How do I know which one best fits my use case?
    * Experience, Experiment, and Research...

> #### Bottom Line:
> When using React, the Model and Intent portions of an MVI architecture must be
> supplied by the user. There are many "bolt on" options. While choices are
> good, they come with responsibility. The only way to make a good choice is to
> truly understand the alternatives.

> #### Quiz 2
> The fact that `React` forces developers to choose their own solution for
> managing state:
>   * is a prodigious evil so heinous that it is an affront on nature itself.
>   * is useful for applications with specialized needs.
>   * has a negative impact on productivity.
>   * is so profound that `React` apps are endowed with spiritual qualities.
>
> [[Answers|Quiz 2]]

[[Next|Obligatory History and Conjecture]]
