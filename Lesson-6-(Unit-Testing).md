![Vue Logo](https://github.com/nashville-software-school/Vue-Workshop/blob/main/images/vue-green-background.png?raw=true)

[![](https://img.shields.io/badge/testing-vitest-purple?logo=vue.js)](https://vitest.dev/)

# Unit Testing w/ Vitest

In this lesson we're going to explore how to unit test our Vue components using a library called [Vitest](https://vitest.dev/) (pronounced v-test). We'll be using the [Scoreboard](https://github.com/nashville-software-school/Vue-Workshop/blob/main/project-vault/scoreboard.md) application from the Project Vault as our example application to test.

> Learning Objectives: By the end of this chapter you should know how to
>
> - Set up a project to use Vitest
> - Create a test plan
> - Write & run unit/integration tests

## Setup

**NOTE**: To follow along with this lesson clone the [workshop repository](https://github.com/nashville-software-school/Vue-Workshop/tree/main) and `cd` into the `projects/scoreboard` folder. Take a few minutes to poke around the code and familiarize yourself with the few components in the project.

If you're starting a new vue application from scratch, getting set up for testing is easy. You may recall that when you run `npm create vue@3` you're prompted on whether you'd like to add Vitest for unit testing. If you were to say "Y" to that prompt, it would automatically set your project up with the necessary dependencies and config file. But if you didn't initially say you wanted unit testing and later realized that you do, worry not! Here are the steps to get your project up and running with Vitest

First thing we need to do is install a few npm dependencies

```
npm install -D vitest jsdom @vue/test-utils
```

Next we need to add a config file for Vitest. At the root of the scoreboard project (make sure you're at the same level as your `vite.config.js` file) add a new file called `vitest.config.js`. Add the following configuration code

```js
import { mergeConfig } from 'vite'
import { defineConfig } from 'vitest/config'
import viteConfig from './vite.config'

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: 'jsdom',
      globals: true
    }
  })
)
```

Lastly, go into your `package.json` file and under the `scripts` section, add a script called "test" like this

> package.json

```json
"scripts": {
  // ...
  "test": "vitest"
}
```

With this script we'll be able to run all of our tests--once we actually have some--from the command line using `npm run test`

## Deciding what to test

Knowing _what_ tests to write is its own skill. There are many wonderful blog posts available that discuss the finer points of what to test and what not to test, but my typical rule of thumb is to take your acceptance criteria and turn those into your test cases. Using the scoreboard application for example, we can see [here](https://github.com/nashville-software-school/Vue-Workshop/blob/main/project-vault/scoreboard.md) what the acceptance criteria was. Lets break these out into a few explicit test cases

- The app should have a header that displays the text "Team 1 vs. Team 2"
- The header should highlight the name of the team that is currently winning
- If the score is tied, the header should not highlight either team name
- Clicking the `+` button should increase the team's score
- Clicking the `-` button should decrease the team's score
- A team's score should not be able to go below 0
- The app should display how much a team is winning by
- The text displaying the lead should use correct pluralization
 
Now that we have our test cases, lets take a look at how we can turn these into actual automated unit tests using code

## Testing the `MatchupTitle` component

The first test case we defined was this:

```
The app should have a header that displays the text "Team 1 vs. Team 2"
```

The component that displays this text is our `MatchupTitle` component so we'll start by testing that. Create a folder inside the `src/components` directory called `__tests__`. Inside this directory make a file named `MatchupTitle.spec.js`. All of the tests for our components will go inside this `__tests__` folder and each component that we write tests for we'll make a new file using this naming convention: `MyAwesomeComponent.spec.js`

If you've never written Javascript unit tests before, this might look a little intimidating at first since we're about to use a bunch of functions that you've never seen. Just remember you can always look up the structure for setting up these tests when you need to. It's only important that you understand on a high level the steps we take in each test:

1. Mount the component that we're testing. If the component we're testing accepts props, we'll explicitly pass it some hardcoded values
2. Perform any actions like a user would. You'll see how we can mimic user interactions like clicking on buttons or typing into inputs
3. Specify the expected result

Here's an example of our first and simplest unit test

> MatchupTitle.spec.js

```js
import { shallowMount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import MatchupTitle from '../MatchupTitle.vue'

describe('MatchupTitle', () => {
  it('should render properly', () => {
    const wrapper = shallowMount(MatchupTitle, {
      props: {
        team1: { name: 'Team 1', score: 0 },
        team2: { name: 'Team 2', score: 0 }
      }
    })
    expect(wrapper.exists()).toBe(true)
  })
})
```

Let's break this code down. All of our test files are going to start with this `describe` function. The first argument we pass to it is the name of the component we're testing. The second argument is a callback function, and inside this function we're going to use a function called  `it` for each individual test we write. If you're thinking that `it` is a weird name for a function, the reason for this is so that your code can read a bit like a sentence e.g. `it should render properly` or `it should highlight the winning team name`.

The first thing this test does is mount the MatchupTitle component using a function named `shallowMount`. There is also a function that we could use called `mount`. The difference between `mount` and `shallowMount` is that if our component had any child components beneath it, the `mount` function will additionally mount all the descendant components while `shallowMount` won't. In the case of our `MatchupTitle` component, it doesn't have any child components so there really is no difference. Notice that we can also pass some hardcoded values in as props to the component inside our call to `shallowMount`. Also notice that the variable that we create from the `shallowMount` function is named `wrapper`. It's typical to name this variable `wrapper` because while it does contain the actual Vue component, it's wrapped inside a bigger object that's got helper methods on it that allow us to interact with it. One of those methods is `exists()`. This simply returns true or false depending on if the component has successfully been mounted.

For every expectation we want to check, we'll use the `expect` function. You can see here that our expectation is that after mounting the MatchupTitle component, calling `wrapper.exists()` should be `true`.

Checking if the component even exists after I mount it might seem like a silly thing to test, but I personally like to do these sort of "sanity checks" because if this test fails, I can quickly see that something is fundamentally wrong with either my component, or the way my test file is set up.

Let's try running this. Open the command line and run

```
npm run test
```

If everything is set up correctly you should see that you've got your first passing test.

Now let's get to our more meaningful test case: "The app should have a header that displays the text Team 1 vs. Team 2". Here is how we can test this assertion

```js
import { shallowMount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import MatchupTitle from '../MatchupTitle.vue'

describe('MatchupTitle', () => {
  it('renders properly', () => {
    const wrapper = shallowMount(MatchupTitle, {
      props: {
        team1: { name: 'Team 1', score: 0 },
        team2: { name: 'Team 2', score: 0 }
      }
    })
    expect(wrapper.exists()).toBe(true)
  })

  it('should display a header with the two team names', () => {
    const wrapper = shallowMount(MatchupTitle, {
      props: {
        team1: { name: 'Team 1', score: 0 },
        team2: { name: 'Team 2', score: 0 }
      }
    })
    expect(wrapper.text()).toBe('Team 1 vs. Team 2')
  })
})
```

Notice here we're once again mounting the component and feeding it some hardcoded props. We're using the `text()` method on the `wrapper` to get the text inside the component and specifying that we expect it to be "Team 1 vs. Team 1". 

Now this test should pass for you, but try changing the team names in the props to something else so you can see what your output looks like when you have a failing test.

Let's look at our next test case:

```
The header should highlight the name of the team that is currently winning
```

Look at the code for our MatchupTitle component and notice that to achieve this feature it's using class binding to conditionally add a css class called "winning" to the appropriate `<span>` element. The way we'll test this in our unit test is by passing props in so one team has a higher score, and asserting that the expected span element has the "winning" class added to it

```js
it('should highlight team 1 if they are winning', () => {
  const wrapper = shallowMount(MatchupTitle, {
    props: {
      team1: { name: 'Team 1', score: 5 },
      team2: { name: 'Team 2', score: 0 }
    }
  })
  const team1Header = wrapper.find('.team-1')
  const team2Header = wrapper.find('.team-2')

  expect(team1Header.classes()).toContain('winning')
  expect(team2Header.classes()).not.toContain('winning')
})
```

We're using a method called `find` on the wrapper. This is essentially the equivalent of `document.querySelector`. We're selecting the 2 spans from the component's template with the classes "team-1" and "team-2" respectively. Then we assert that our expectation is that the css classes on the Team 1 span includes the "winning" class and the Team 2 span doesn't.

Lastly we can test that if the score is tied that neither span has the "winning" class on it

```js
it('should not highlight any team if the score is tied', () => {
  const wrapper = shallowMount(MatchupTitle, {
    props: {
      team1: { name: 'Team 1', score: 5 },
      team2: { name: 'Team 2', score: 5 }
    }
  })
  const team1Header = wrapper.find('.team-1')
  const team2Header = wrapper.find('.team-2')

  expect(team1Header.classes()).not.toContain('winning')
  expect(team2Header.classes()).not.toContain('winning')
})
```

## Testing the GameStatus component

The 2 test cases that go along with the GameStatus component are

```
The app should display how much a team is winning by
The text displaying the lead should use correct pluralization
```

Create a new file in the `__tests__` directory named `GameStatus.spec.js` and see if you can write these tests yourself. If you need help, expand the section below to see the solution. 

<details>
  <summary>Check solution</summary>
  

  ```js
import { shallowMount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import GameStatus from '../GameStatus.vue'

describe('GameStatus', () => {
  it('renders properly', () => {
    const wrapper = shallowMount(GameStatus, {
      props: {
        team1: { name: 'Team 1', score: 0 },
        team2: { name: 'Team 2', score: 0 }
      }
    })
    expect(wrapper.exists()).toBe(true)
  })

  it('shows when the game is tied', () => {
    const wrapper = shallowMount(GameStatus, {
      props: {
        team1: { name: 'Team 1', score: 10 },
        team2: { name: 'Team 2', score: 10 }
      }
    })
    expect(wrapper.text()).toBe('The game is currently tied')
  })

  it('shows when a team is leading by a single point', () => {
    const wrapper = shallowMount(GameStatus, {
      props: {
        team1: { name: 'Team 1', score: 11 },
        team2: { name: 'Team 2', score: 10 }
      }
    })
    expect(wrapper.text()).toBe('Team 1 is leading by 1 point')
  })

  it('shows when a team is leading by multiple points', () => {
    const wrapper = shallowMount(GameStatus, {
      props: {
        team1: { name: 'Team 1', score: 10 },
        team2: { name: 'Team 2', score: 15 }
      }
    })
    expect(wrapper.text()).toBe('Team 2 is leading by 5 points')
  })
})

  ```
</details>

## Integration tests with the ScoreBoard component

For the remaining test cases we're going to do something called integration testing. The difference in the example is slight, but while unit testing focuses on testing just a single component, integration tests will test entire sections of your application using multiple components. 

So for these last tests we're going to mount the ScoreBoard component and we're going to use the `mount` function instead of the `shallowMount` function. This will result in not just the ScoreBoard getting mounted but also its child components, which are MatchupTitle, GameStatus, and ScoreCard

Start by creating the `ScoreBoard.spec.js` file and putting in the initial "sanity check" test

```js
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import ScoreBoard from '../ScoreBoard.vue'

describe('ScoreBoard', () => {
  it('renders properly', () => {
    const wrapper = mount(ScoreBoard)
    expect(wrapper.exists()).toBe(true)
  })
})
```

Now let's add a test to check if clicking the `+` button is working correctly. The scenario we want to simulate is that if a user clicked one team's `+` button 3 times, the score should be 3. Here's how we can achieve that:

```js
it('should increase the score when the + button is clicked', async () => {
  const wrapper = mount(ScoreBoard)
  const scoreCards = wrapper.findAll('.score-card')

  expect(scoreCards.length).toBe(2) // Sanity check to confirm we've correctly selected the 2 score cards

  const team1ScoreCard = scoreCards[0]
  const addButton = team1ScoreCard.find('.button-add')

  await addButton.trigger('click')
  await addButton.trigger('click')
  await addButton.trigger('click')

  const score = team1ScoreCard.find('.score')

  expect(score.text()).toBe('3')
})
```

In this code we're mounting the component and then grabbing the 2 `<div>` elements with the class of "score-card" (FYI these are located in the `ScoreCard.vue` template) using the `findAll` method. Although it's not really necessary, we do a quick sanity check to make sure that we correctly selected the 2 score card elements. We then search for the button element within team 1's score card. To simulate events on an element we can use the `trigger` method. This method is asynchronous so notice that we need to add the `await` keyword in front of it. Finally we select the element with the class of `score` and check its text to confirm that it is 3.

Now see if you can write the 2 last test cases to confirm that the `-` button decreases the score, and that a team's score can't decrease past 0. If you need help you can expand the solution below.

<details>
  <summary>Check solution</summary>
  

  ```js
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import ScoreBoard from '../ScoreBoard.vue'

describe('ScoreBoard', () => {
  it('renders properly', () => {
    const wrapper = mount(ScoreBoard)
    expect(wrapper.exists()).toBe(true)
  })

  it('increases score when + button is clicked', async () => {
    const wrapper = mount(ScoreBoard)
    const scoreCards = wrapper.findAll('.score-card')

    expect(scoreCards.length).toBe(2) // Sanity check to confirm we've correctly selected the 2 score cards

    const team1ScoreCard = scoreCards[0]
    const addButton = team1ScoreCard.find('.button-add')
    const score = team1ScoreCard.find('.score')

    await addButton.trigger('click')
    await addButton.trigger('click')
    await addButton.trigger('click')

    expect(score.text()).toBe('3')
  })

  it('decreases score when - button is clicked', async () => {
    const wrapper = mount(ScoreBoard)
    const scoreCards = wrapper.findAll('.score-card')

    expect(scoreCards.length).toBe(2) // Confirm we've correctly selected the 2 score cards

    const team1ScoreCard = scoreCards[0]
    const addButton = team1ScoreCard.find('.button-add')
    const minusButton = team1ScoreCard.find('.button-minus')
    const score = team1ScoreCard.find('.score')

    // Add three points then take away 1
    await addButton.trigger('click')
    await addButton.trigger('click')
    await addButton.trigger('click')
    await minusButton.trigger('click')

    expect(score.text()).toBe('2')
  })

  it('does not allow score below 0', async () => {
    const wrapper = mount(ScoreBoard)
    const scoreCards = wrapper.findAll('.score-card')

    expect(scoreCards.length).toBe(2) // Confirm we've correctly selected the 2 score cards

    const team1ScoreCard = scoreCards[0]
    const minusButton = team1ScoreCard.find('.button-minus')
    const score = team1ScoreCard.find('.score')

    await minusButton.trigger('click')
    await minusButton.trigger('click')
    await minusButton.trigger('click')

    expect(score.text()).toBe('0')
  })
})
  ```
</details>
 