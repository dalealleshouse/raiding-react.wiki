Unstated is a neophyte in the `React` ecosystem that is currently enjoying a
good deal of hype. The fact that it is built on top of [[React Context API]] is
fairly obvious from it's use.

> #### Exercise 9:
> 1. Navigate to the `unstated` directory and run the following commands:
>
>       ```bash
>       npm install
>       npm start
>       ```
> 2. Once the app loads, play the `Walk the Plank` game to familiarize yourself
>    with the app
>
> 3. Open the `unstated` folder using your favorite editor (it bears repeating,
>    that editor should be VIM...) and familiarize yourself with the app.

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

> #### Exercise 10:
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
