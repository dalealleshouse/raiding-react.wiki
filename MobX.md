### Presented by Dale Alleshouse

`MobX` is an example of a canonical implementation of the observer pattern. Much
like `Redux`, `MobX` can be used independently of `React`. The `mobx-react`
library provides "glue" between `React` and `MobX`. The guiding `MobX`
Philosophy is summarised below:

- Anything that can be derived from the application state, should be derived.
- First library to combine reactivity with synchronous transactions.
- Explicitly distinguishes the concept of derived-values and automatic side
    effects (reactions)

> #### Aside 
>
> **Observer Pattern**: Defines a one-to-many dependency between objects
> so that when one object changes state, all its dependents are notified and
> update automatically.


> #### Exercise 11:
> 1. Navigate to the `mobx` directory and run the following commands:
>
>       ``` bash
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
>    pointing toward VIM at this point) and familiarize yourself with the code.

Import Concepts:
- While `Redux` relies on immutable state snapshots and reference comparisons
    to check for changes, `MobX` uses mutable state and a granular notification
    system to track state changes.

- Much like `React Context API`, `MobX` stores are standard JavaScript objects.
    ```
    // AppStore.ts
    export class AppStore {
        ...
    }
    ```

- There are two options for wrapping `MobX` store members: functions and
    decorators. Functions make for fairly ugly code. Decorators are prettier;
    however, the decorator standard is not yet finalized. Babel and Typescript
    both have implementations, but they are subject to change. (In fact, they
    already have changed a few times. This is why there are Babel and Typescript
    packages for both proposed and legacy decorators.) Consumers should
    carefully consider this! The project uses decorators for the sake of brevity
    and readable code. At some point, the app may need reworked.

- Properties on the store object decorated with `@observable` will trigger a
    re-render of `React` components that have been decorated with `@observer`. 
    ``` typescript
    // AppStore.ts
    export class AppStore {
        ...
      @observable
      numberOfPirates: GameSize = 3;
      ...
    }

    // GameBoard.tsx
    @observer
    export default class GameBoard extends React.Component<AppStoreProps> {
        ...
    }
    ```

- Although not explicitly required, it is a good practice to decorate all code
    that updates store properties with `@action`. Actions ensure that each
    function invocation triggers a single re-render.
    ``` typescript
    // AppStroe.ts
    export class AppStore {
      ...
      @action.bound
      checkAnswers(): void {
        ...
      }
      ...
    }
    ```

- The `mobx-redux` package uses `React Context API` to distribute the state
    object throughout the app. Components decorated with `@inject`
    automatically get the store via props.

    ``` typescript
    // index.tsx
    import {Provider} from 'mobx-react';
    import appStore from './AppStore';

    ReactDOM.render(
      <Provider store={appStore}>
        <App />
      </Provider>,
      document.getElementById('root'),
    );

    // GameBoard.tsx
    @inject('store')
    @observer
    export default class GameBoard extends React.Component<AppStoreProps> {
      render() {
        const puzzle = this.props.store!.puzzle;
        ...
      }
    }
    ```

> #### Exercise 12:
> 1. Add a *New Game* button to the `AnswerBoard` component.
>       - The button should only be visible when `puzzleState` from the
>         `AppStore` is equal to `PuzzleState.SOLVED.`
>       - When clicked, a new game should start with all relevant state reset.
>
> 2. Create a new component named `GameScore`. Use `GameSizeSelector` as a
>    template. Placement and styling is completely up to you.
>       - Every time wrong answers are submitted, the score should decrement
>       - Every time correct answers are submitted, the score should be
>         incremented

### Pros
- Enables sharing state between components that do not have a parent/child
    relationship.
- Provides very granular control over component render cycles.
- Negates the need for calling something like `setState` on every applicable
    state mutation.
- Terse syntax with minimal boilerplate code.

### Cons
- Complexity - Although `MobX` is less complex to implement than `Redux`, it is
    much more conceptually complex.
- Opacity
- Relies on "magical" constructs.
- `MobX` has a comparatively steep learning curve. Therefore, this workshop
    neglected minutia. It is *highly* recommended that consumers engage in self
    study. The book *MobX Quick Start Guide: Supercharge the client state in
    your React apps with MobX* by Pavan Podila and Michel Weststrate is highly
    recommended.

[[Next|Recommendations]]
