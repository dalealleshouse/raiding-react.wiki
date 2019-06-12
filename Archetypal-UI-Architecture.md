### Presented by Natalie Brock

UI Architectures
- Model View Controller (MVC)
- Model View Presenter (MVP)
- Model View View-Model (MVVM)
- Model View Intent (MVI)

Does it matter?
- Absolutely, in some contexts it does

Does it matter to us?
- Maybe, but that's a problem for another day...
- Today, assume MVI is what we are *aspiring* to.

Model View Intent

![Model-View-Intent](mvi.png)

- Model
    * Single source of truth
    * Holds entire state of the UI
        ```javascript
        let model = {};
        ```
- View
    * Transforms the model into a UI
    * At any moment, the UI can be generated from nothing but the model
    * `React` portion of the architecture.
        ```javascript
         let view = (m) => <.../>;
         ```
- Intent
    * User actions, system events, etc...
    * Intents are applied to the model, which is passed to the view to generate
        a new UI
        ```javascript 
        let update = (model, intent) => new_model;
       ```
- Essentially a finite state machine
    * Model represents all possible states
    * Intents represent all possible transitions

> #### Bottom Line:
> MVI is the UI architecture that we should be aspiring to. The model is the
> entirety of state. The view generates a UI from the model. Intents act upon
> the model to mutate the model.

> #### Quiz 1
> What portion of the MVI architecture does `React` provide?
>   * Model
>   * View
>   * Intent
>
> [[Answers|Quiz 1]]

[[Next|Why is State Management Hard in React]]
