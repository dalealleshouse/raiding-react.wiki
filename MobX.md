### Presented by Josh Lazar

`MobX` is an example of a canonical implementation of the observer pattern. Much
like `Redux`, `MobX` can be used independently of `React`. The `mobx-react`
library provides "glue" between `React` and `MobX`.

> #### Exercise 11:
> 1. Navigate to the `mobx` directory and run the following commands:
>
>       ```bash
>       npm install
>       npm start
>       ```
> 2. Take a minute to congratulate yourself on your adept use of npm commands
>    throughout the course of this workshop.
>
> 3. Once the app loads, play the `Divide the Booty` game to familiarize
>    yourself with the app
>
> 4. Open the `mobx` folder using your favorite editor (intuition should be
>    pointing toward VIM at this point) and familiarize yourself with the app.

Import Concepts:
- Unstated looks *very* similar to `React Context API`.

- Unstated requires the top level component to be wrapped in a `Provider`.
    * Although not explicitly shown in the examples, it's possible to inject
        `Subscriber` mocks into the `Provider` for testing purposes.
    ``` javascript
    // index.js
    ReactDOM.render(
      <Provider>
        <WalkThePlank />
      </Provider>,
      document.getElementById('root'),
    );
    ```

- Unstated holds all application state in an object the extends `Container`.
    Additionally, all state mutations utilize the container's `setState` method.
    *  Unstated's `setState` method runs asynchronously and returns a promise
        (not demonstrated here).

    ``` javascript
    // StateContainer.js
    export default class StateContainer extends Container {
      state = {...defaultState};

      chooseLetter(letter) {
      ...
        this.setState({
        ...
        });
      }

      newGame() {
        this.setState({...defaultState, phrase: sample(phrases)});
      }
    }
    ```

- Components consume state via a `Subcribe` component.

    ``` javascript
    // Letter.js
    function displayLetter(letter, chosen) {
      if (letter === ' ' || chosen.includes(letter)) return letter;

      return '_';
    }

    export default function(props) {
      return (
        <Subscribe to={[StateContainer]}>
          {container => (
            <span className="m-1">
              {displayLetter(props.letter, container.state.chosenLetters)}
            </span>
          )}
        </Subscribe>
      );
    }
    ```

> #### Exercise 12:
> 1. Add a *Custom Phrase* button to the `Footer` component.
>
> 2. Add a Text Box to the `Footer` component.
>
> 3. Add a method to the `StateContainer` component that accepts a custom
>    phrase, transforms the phrase into uppercase letters, and sets the phrase
>    on the state object.
>       * Don't forget to reset any other relevant state
>       * Ensure your method doesn't mutate the state, that the resposiblity of
>         the `setstate` method.

[[Next|Recommendations]]
has a comparatively steep learning curve, but provides granular control over

MobX uses a much stronger version of the observer pattern

- Observer Pattern: Define a one-to-many dependency between objects so that when
    one object changes state, all its dependents are notified and update
    automatically.

- MobX Philosophy
    * Anything that can be derived from the application state, should be
        derived. Automatically
    * First library to combine reactivity with synchronous transactions
    * explicitly distinguish the concept of derived-values and automatic side
        effects (reactions)

Redux relies on immutable state snapshots and reference comparisons between two
snapshots to check for changes

MobX uses mutable state and a granular notification system to track state
changes


A few words on decorators:
- Although many examples use decorators, it is irresponsible IMO. The standard
    is not yet finalized and has already changed a few times. This is why there
    are Babel and TypeScript packages for both proposed and legacy decorators.
    Including them now will virtually guarantee code that breaks in the future.

Actions are responsible for triggering observables after they complete
