> _We build software._ 

<img src="http://www.datamation.com/imagesvr_ce/4265/software-development.jpg" height="320px" align="right">
 
### Contents

- [Lean principles](#lean-principles)  
  - [Eliminate waste](#)
  - [Amplify learning](#)
  - [Decide as late as possible](#)
  - [Empower the team](#)
  - [Build quality in](#)
  - [See the whole](#)
- [Lean software practices](#)
- [The art of GyShiDo]()

### Bonus resources
- **[`Team resources for badassery`](#team-resources-for-badassery)**

---

# Lean principles
Culture is important, more so is how it maps to our development process. If we're transparent, open, and iterative, our process of delivering product and software should focus meeting those objectives. This here's a primer on **Lean Software Development** with some homegrown adjustments and additional references for `badassery`.

Lean software development can be summarized by seven principles:

1. [Eliminate-waste](#eliminate-waste)
2. [Amplify learning](#amplify-learning)
3. [Decide as late as possible](#decide-as-late-as-possible)
4. [Deliver as fast as possible](#deliver-as-fast-as-possible)
5. [Empower the team](#empower-the-team)
6. [Build quality in](#build-quality-in)
7. [See the whole](#see-the-whole)

## Eliminate waste
<img src="https://cloud.githubusercontent.com/assets/147231/22517753/0c0340e4-e85f-11e6-9c13-d938da897428.png" height="300px" align="right">
Lean philosophy regards everything not adding value to the customer as waste.  Such waste may include:

- Unnecessary code and functionality
- Delay in the software development process
- Unclear requirements
- Avoidable process repetition (often caused by insufficient testing)
- Bureaucracy
- Slow internal communication


In order to eliminate waste, one should be able to recognize it. If some activity could be bypassed or the result could be achieved without it, it is waste. Partially done coding eventually abandoned during the software development process is waste. Extra processes and features not often used by customers are waste. Waiting for other activities, teams, processes is waste. Defects and lower quality are waste. **Managerial overhead not producing real value is waste. **...good thing our world is flat and we use [Holacracy](http://www.holacracy.org/).

> _A [value stream mapping](https://en.wikipedia.org/wiki/Value_stream_mapping) technique is used to identify waste. We use this methodology to point out sources of waste and to eliminate them.  Waste-removal should take place iteratively until even seemingly essential processes and procedures are liquidated._

## Amplify learning
Software development is a [`continuous learning process`](https://en.wikipedia.org/wiki/Reflective_practice) with the additional challenge of development teams and end product sizes. The best approach for improving a software development environment is to **amplify learning**. The accumulation of defects should be prevented by running tests as soon as the code is written. _Instead of adding more documentation or detailed planning, different ideas could be tried by writing code and building._ The process of user requirements gathering could be simplified by presenting screens to the end-users and getting their input.

The learning process is sped up by usage of short iteration cycles – each one coupled with refactoring and [integration testing](https://en.wikipedia.org/wiki/Integration_testing). Increasing feedback via short feedback sessions with real customers helps when determining the current phase of development and adjusting efforts for future improvements. During those short sessions both customer reps and the our development team learn more about the domain problem and figure out possible solutions for further development. This way, the customers better understand their needs, based on the existing result of development efforts, and developers learn how to better satisfy those needs.  

> Another idea in the communication and learning process with a customer is [_set-based development_](http://xp123.com/articles/set-based-concurrent-engineering/) – this concentrates on communicating the constraints of the future solution and not the possible solutions, thus promoting the birth of the solution via dialogue.

## Decide as late as possible
As software development is always associated with some uncertainty, better results should be achieved with an options-based approach, delaying decisions as much as possible until they can be made _based on facts and not on uncertain assumptions and predictions_. The more complex a system is, the more capacity for change should be built into it, thus enabling the delay of important and crucial commitments. The iterative approach promotes this principle – the ability to adapt to changes and correct mistakes, which might be very costly if discovered after the release of the system.

An [agile software development](https://en.wikipedia.org/wiki/Agile_software_development) approach can move the building of options earlier for users, thus delaying certain crucial decisions until users have realized their needs better. This also allows later adaptation to changes and the prevention of costly earlier technology-bounded decisions. This does not mean that no planning should be involved – on the contrary, planning activities should be concentrated on the different options and adapting to the current situation, as well as clarifying confusing situations by establishing patterns for rapid action. Evaluating different options is effective as soon as it is realized that they are not free, but provide the needed flexibility for late decision making.

## Deliver as fast as possible
In the era of rapid technology evolution, it is not the biggest that survives, but the fastest. The sooner the end product is delivered without major defects, the sooner feedback can be received, and incorporated into the next [iteration](https://en.wikipedia.org/wiki/Iteration). The shorter the iterations, the better the learning and communication within the entire team. With speed, decisions can be delayed. Speed assures the fulfilling of the user's present needs and not what they required yesterday.  This gives them the opportunity to delay making up their minds about what they really require until they gain better knowledge. Users value rapid delivery of a *quality* product.

The [Just in time](https://en.wikipedia.org/wiki/Just_in_time_(business)) production ideology could be applied to software development, recognizing its specific requirements and environment. This is achieved by presenting the needed result and letting the team organize itself and divide the tasks for accomplishing the needed result for a specific iteration (sprint/version number). At the beginning, the user provides the needed input.  This could be simply presented in small cards or [user stories](https://en.wikipedia.org/wiki/User_story) – the developers estimate the time needed for the implementation of each card. This was, the work organization changes into [self-pulling system](https://en.wikipedia.org/wiki/Kanban_cards) – each morning during a stand-up meeting, each member of the team reviews what has been done yesterday, what is to be done today and tomorrow, and prompts for any inputs needed from circle members or the those whoa are representing the customer. This requires transparency of the process, which is also beneficial for team communication.

Another key idea in Toyota's Product Development System is _set-based design_. If a new brake system is needed for a car, for example, three teams may design solutions to the same problem. Each team learns about the problem space and designs a potential solution. As a solution is deemed unreasonable, it is cut. At the end of a period, the surviving designs are compared and one is chosen, perhaps with some modifications based on learning from the others - a great example of deferring commitment until the last possible moment. Software decisions could also benefit from this practice to minimize the risk brought on by big up-front design.

## Empower the team

<img src="https://cloud.githubusercontent.com/assets/147231/22518015/ed2896f0-e85f-11e6-905d-f240612ee3de.jpeg" height="320px" align="center">

There has been a traditional belief in most businesses about decision-making in the organization – the managers tell the workers how to do their own job. In a "Work-Out technique" or in Holacracy, the roles are turned – the managers are taught how to listen to the developers, so they can explain better what actions might be taken, as well as provide suggestions for improvements. The lean approach favors the aphorism ["find good people and let them do their own job."](http://books.google.com/books?id=SLIkMhB2ew0C&pg=PA54) - encouraging progress, catching errors, and removing impediments, but not micro-managing.

Another mistaken belief has been the consideration of people as resources. People might be resources from the point of view of a statistical data sheet, but in software development, as well as any organizational business, people do need something more than just the list of tasks and the _assurance that they will not be disturbed during the completion of the tasks_. 

> **People need motivation and a higher purpose to work for – purpose within the reachable reality, with the assurance that the team might choose its own commitments.**

All of our developers should be given access to the user or the customer; the team or circle leader should provide support and help in difficult situations, as well as ensure that skepticism does not ruin the team’s spirit.

## Build quality in
The customer needs to have an overall experience of the System. This is the so-called perceived integrity: how it is being advertised, delivered, deployed, accessed, how intuitive its use is, price and how well it solves problems.

<img src="https://cloud.githubusercontent.com/assets/147231/22515698/3424b9ce-e858-11e6-9ccc-22d0ea333d66.png" height="300px" align="right">

Conceptual integrity means that the system’s separate components work well together as a whole with balance between flexibility, maintainability, efficiency, and responsiveness. This could be achieved by understanding the problem domain and solving it at the same time, not sequentially. The needed information is received in small batch pieces – not in one vast chunk with preferable face-to-face communication and not any written documentation. The information flow should be constant in both directions – from customer to developers and back, thus avoiding the large stressful amount of information after long development in isolation.

One of the healthy ways towards integral architecture is [refactoring](https://en.wikipedia.org/wiki/Refactoring).  As more features are added to the original code base, the harder it becomes to add further improvements. Refactoring is about keeping simplicity, clarity, minimum number of features in the code. Repetitions in the code are signs of bad code designs and should be avoided. The complete and automated building process should be accompanied by a complete and automated suite of developer and customer tests, having the same versioning, synchronization and semantics as the current state of the System. At the end the integrity should be verified with thorough testing, thus ensuring the System does what the customer expects it to. Automated tests are also considered part of the production process, and therefore if they do not add value they should be considered waste.  Automated testing should not be a goal, but rather a means to an end, specifically the reduction of defects.

## See the whole
<img src="https://cloud.githubusercontent.com/assets/147231/22518144/6ac9de52-e860-11e6-875c-7f010d5e0931.jpg" height="300px" align="right">

Software systems nowadays are not simply the sum of their parts, but also the product of their interactions. Defects in software tend to accumulate during the development process – by decomposing the big tasks into smaller tasks, and by standardizing different stages of development, the root causes of defects should be found and eliminated. The larger the system, the more organizations that are involved in its development and the more parts are developed by different teams, the greater the importance of having well defined relationships between different vendors, in order to produce a system with smoothly interacting components. During a longer period of development, a stronger subcontractor network is far more beneficial than short-term profit optimizing, which does not enable win-win relationships.

Lean thinking has to be understood well by all members of a project, before implementing in a concrete, real-life situation. "Think big, act small, fail fast; learn rapidly [Mary Poppendieck](http://books.google.com/books?id=hQk4S7asBi4C&pg=PA182|year=2003|publisher=Addison-Wesley Professional|isbn=978-0-321-15078-3|pages=182–) – these slogans summarize the importance of understanding the field and the suitability of implementing lean principles along the whole software development process. Only when all of the lean principles are implemented together, combined with strong "common sense" with respect to the working environment, is there a basis for success in software development.


---

# Lean software practices

Lean software development practices, or what the Poppendiecks call "tools" are expressed slightly differently from their equivalents in Agile software development, but there are parallels.   Examples of such practices include:

- Seeing [waste](https://en.wikipedia.org/wiki/Muda_(Japanese_term))
- [Value stream mapping](https://en.wikipedia.org/wiki/Value_stream_mapping)
- [Set-based development](https://en.wikipedia.org/wiki/Theory_of_constraints)
- [Pull systems](https://en.wikipedia.org/wiki/Kanban_cards)
- [Queuing theory](https://en.wikipedia.org/wiki/Queuing_theory)
- [Motivation](https://en.wikipedia.org/wiki/Motivation)
- [Measurements](https://en.wikipedia.org/wiki/Measurements)
- [TDD](https://en.wikipedia.org/wiki/TDD)

> Some of the tools map quite easily to `Agile` and `Holacracy` methods.  
> Lean [`Workcells`](https://en.wikipedia.org/wiki/Workcell), for example are expressed in Agile methods as [`cross-functional teams`](https://en.wikipedia.org/wiki/Cross-functional_team) and [`Holacracy`](http://www.holacracy.org/) as [`circles`](https://en.wikipedia.org/wiki/Holacracy#Circle_structure)

---

# The Art of [`GyShiDo`](https://gyshido.com)

| Relentless Focus  | Single Task  | Boring Consistency  | No Bullshit  | No Meetings  | Follow Up  |
|---|---|---|---|---|---|
| Focus on the 10% of your activities which drive most of the value. Relentlessly. | Multitasking is a myth. By doing multiple things at the same time we keep ourselves busy doing shitty work with lousy outcomes. Laser sharp focus. | Do the right things over and over again. Consistency forms habits. Habits make hard things effortless. | Don’t bullshit yourself or others. Apply brutal honesty and transparency to everything you do. | Meetings come in only two forms: Standing or social. If it’s social, it’s over breakfast, lunch, coffee, dinner or drinks. If not – don’t sit down. | Don’t let others wait for your part of the job. Ever. |

[![](https://images.bigcartel.com/product_images/181158893/poster_18x24_transparent_mockup.png?auto=format&fit=max&w=1200)](https://gyshido.com/)

---

# Team Resources for badassery
- **A simple [lean software overview](http://www.slideshare.net/PavelDabrytski/lean-vs-scrum)**
- **[GyShiDo](http://gyshido.com) every day**
- **[We live in greatness](http://liveingreatness.com/core-protocols/the-core-commitments) through 11 core commitments**
- **[Getting real](https://gettingreal.37signals.com/) is what we do**
- **[Lean UX](https://www.interaction-design.org/literature/article/a-simple-introduction-to-lean-ux), or how to [get out of the deliverables business](https://www.smashingmagazine.com/2011/03/lean-ux-getting-out-of-the-deliverables-business/)**
  - **A book on [lean ux](http://www.jeffgothelf.com/lean-ux-book/)**
- [Agile manifesto](http://www.agilemanifesto.org/principles.html)
