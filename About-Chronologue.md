## Why have an example project? 
* We can provide a good contextual example for use in TGD templates.
* We have another layer of testing and create a feedback mechanism for improving teh quality of TGD templates.
* We don't offend real projects for not being picked as our example project.
* We can give examples of what not to do without hurting anyone's feelings.
* We create and maintain the content - so it doesn't become dated, is still best practice, and it's not associated with murderers.

## The idea of Chronologue as our example project
* Feels technical but isn't technical
* It's so redonkulous that it wouldn't already exist
* It's cool and fun and might go viral and we can potentially nerd-snipe people into actually trying to create it. Imagine if we got a celebrity contributor!?
* It's simple enough that people don't need to be familiar with any existing time travel lore BUT we can reference fandoms if we want.
* It's complex enough (has the breadth to scale) to be able to give us the scope to create the many documents we're going to need to create.

## Things we know about Chronologue
It's hand-wavey science. Like Unobtanium. It's a [MacGuffin](https://en.wikipedia.org/wiki/MacGuffin).
It is a calendar translation utility for time travelers. It's code but compiling the code takes forever. Like machine learning models: you can make them but you don't if you're an ordinary person. Nobody has their own. 
It's an API.

**API** Our API interfaces with the node. Nobody has their own. It's extensible, so you can add plugins. Tools that might be useful for writing a fake API: [Stoplight](https://stoplight.io/), [mockAPI](https://www.mockapi.io/)

**SDK** Ours is the lowest level call that interacts with the Thigpen node, then there are SDK's on top of that so you can  have different libraries. For example, if you're using JavaScript - use this module. If you're building a stopwatch with dials etc, then use the IoTime module.

**Config files** If you want to add a new calendar to the list of calendars, that's a spec like a JSON or YAML document so we need to document that configuration.  

**SaaS** Where you sign up and it runs the API bit for you. We can document instructions to how to sign up for an account, etc.

**Desktop or mobile app** We can document interacting with a UI.

**Integration** If you're using x-platform, what are the integration points? Tardis3000, using it as an onboard system. 

## Style

Chronologue is always capitalized.

Preferred Term  | Avoid These Terms  |  Explanation
--------------- | -----------------  |  -----------
Chronologue     | Chronolog          |  British English spelling
Chronologue      | The Chronologue    |  Only use the definite article (The) when referring to the project itself.
The Chronologue project...|  | Only use the definite article (The) when referring to the project itself. 
Chronologue helps you... |  | Chronologue is singular

## Sample list of docs we want to create for Chronologue
* Reference
  * api-reference
  * Glossary
  * FAQ
* Manual
  * User guide
  * Installation guide
  * Developers' guide
  * Administrators’ guide
  * Defining personas guide
* Task
  * Tutorial
  * How-to
  * API-quickstart
* Concept
  * Business overview (About page, Landing page)
  * Technical overview
  * Case Study
  * White paper
  * Explanation
* Community
  * Community guidelines
  * README
  * Contributors' guide
  * Code of Conduct
  * Project Governance
  * License
* Style guides
  * Code/Developer style guide
  * Documentation style guide
* Release notes
* Logging
* Pull request template
* Issue reporting template
* Comments (structured comments you can grok and grep)
* Error messages
* Planning
  * Information Architecture
  * Documentation Plan
* Requirements
  * User Stories
  * Engineering Requirements
* Tests
