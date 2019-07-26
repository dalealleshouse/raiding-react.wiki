### Presented by Howie Reith

**UI Architectures:**
- Model View Controller (MVC)
- Model View Presenter (MVP)
- Model View View-Model (MVVM)
- Model View Intent (MVI)

The lines differentiating architectures can be fuzzy, so don't get too caught up in it.

Figuring out what architecture is best for your use case can be very important, however that would be a workshop all on its own.

We're going to assume we've decided that Model - View - Intent is what we need, since that's what React is.

#### Finite State Machine

A Finite State Machine is a computation model that handles sequential logic.

A finite state machine...

- Has a fixed set of states it can be in.
- Can only be in one state at a time.
- Has a sequence of inputs sent into the machine.
- Has a set of transitions for every state and every transition is associated with an input pointing to a state.

This is essentially what an MVI architecture is.

#### Model View Intent

![Model-View-Intent](mvi.png)

- Model
    * Single source of truth
    * Holds entire state of the UI
    * In React, you're likely familiar with this as "state."
        ```javascript
        let model = {};
        ```

- View
    * Transforms the model into a UI. This is basically your "HTML."
    * At any moment, the UI can be generated from nothing but the model. It is completely deterministic.
    * This is the portion of the architecture React provides.
        ```javascript
         let view = (m) => <.../>;
         ```

- Intent
    * These are your user actions, system events, etc.
    * Intents are applied to the model (sort of, more on this in a moment), which is passed to the view to generate
        a new UI
        ```javascript 
        let update = (model, intent) => new_model;
       ```

In an MVI, the model represents all possible states and the intents represent all possible transitions.

The model is immutable - it cannot be directly modified. So when we do an update, we accept a model and an intent and return a new model that's a modified clone of the original. The view is then built with this new returned model.

#### Bottom Line:
MVI is the UI architecture that we should be aspiring to. The model is the
entirety of state. The view generates a UI from the model. Intents act upon
the model and return a modified clone of the model.

> #### Quiz 1
> What portion of the MVI architecture does `React` provide?
>   * Model
>   * View
>   * Intent
>
> [[Answers|Quiz 1]]

[[Next|Why is State Management Hard in React]]
