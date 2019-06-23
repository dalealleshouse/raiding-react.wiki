### Presented by Dale Alleshouse

One of the great software development myths is that there is a "right way" to do
things. There are rarely clear-cut problems with solutions that are innately
better than others. Every advantage is shackled to a trade-off. The context
(requirements, quality attributes, number of developers, existing standards,
culture, etc...) surrounding an application determine the best way to balance
the trade-offs. Choosing the right `React` state management solution is no
different. The best course of action is to understand the ecosystem surrounding
your application, understand the options, and choose the simplest option that
fits your needs. Recall the state management continuum:

![React State Management Continuum](continuum.png)

Keeping the above in mind, below are general recommendations:

1. Use local component state whenever possible.
1. Use libraries to abstract away boilerplate.
1. If there are many components localized to a tree that share state, use
   `React`'s context API.
1. If you have an absolute need for sharing state globally, try something simple
   like `Unstated`.
1. If you have an explicit need for the advanced functionality provided by
   `Redux`, use it. An example is a requirement to hook into each and every
   state update.
1. If you have an explicit need for granular control of render cycles that can't
   be accommodated easily by `shouldComponentUpdate`, consider using `MobX`.

The obvious counter-argument to the above recommendations is that it burdens the
developer with choices. If there is a single "accepted" way to deal with state,
developers are free to solve the problems at hand without the added cognitive
load of determining the best way to plumb the data. This is a fair point which
is addressed as follows:

- The choice of an unopinionated framework such as `React` implies a bias toward
   developer options. If this is not the intent, it may be a good idea to
   reevaluate the choice of front end frameworks.
- Forcing the use of a single solution with enough complexity to solve all problems
    violates the principle of simplicity.

In closing, a few quotes from the book "Extreme Programming Explained, Second
Edition" that should influence the decision on which state management solution
to choose:

- "Simplicity is the most intensely intellectual of the XP values. To make a
    system simple enough to gracefully solve only today's problem is hard work."
- "Simplicity only makes sense in context" (It must be simple for the consumer,
    in this case, the developers using state management)
- "the system should have the fewest elements possible"
