## Productivity Engineering
The ideal team follows Lean UX style GyShiDo method to building software. Today, I’ll talk about the tools we use to implement Canso-Flavored [GyShiDo](http://gyshido.com/) (similar to Kanban or Scrum or Agile or Lean - but better). But first, let's quickly discuss how we got here and where you likely are.

GyShiDo:

1. First, we’ll talk about our product engineering process [Canso-Flavored GyShiDo[(#ct-flavored-gyshido).
2. Second, we’ll talk about the implementations of this process: one using [Waffle](http://waffle.io) and the other using [Github Issues](https://github.com/).

### Canso-Flavored GyShiDo
#### WHAT GOES IN A SPRINT STORY
We call a unit of task to be completed a story. Every time a story gets added to the backlog (an inbox of stories), it should contain an initial story spec.

An initial story spec should answer the following questions with varying degrees of completion:

* Why does it matter?
* Who is it for? What are the use cases?
* Future Considerations
* How will we know/measure if we’ve succeeded?
* Requirements list
* Implementation todo list

We then run a weekly sprint to work on a set of chosen stories and their various tasks.

#### WHERE STORIES GO
In Canso-Flavored GyShiDo, a story goes through the following steps from top to bottom:

1. **Gathering Requirements:** This is the backlog (inbox). Not ready to discuss because the initial story spec is incomplete.
2. **Planning:** Initial story spec is written, and therefore ready to discuss during the next sprint planning.
3. **Sprint Candidates:** Story spec has been discussed. During a sprint planning meeting, we look at this list and decide which stories go on our next weekly sprint.
4. **Ready:** Story is part of the current sprint, but no code is written.
5. **In Progress:** Story is part of the current sprint and actively being worked on.
6. **Testing:** Story is implemented in a staging environment and needs to be tested & approved by the product owner.
7. **Code Review:** Story is accepted and needs to be code-reviewed by some other engineer.
8. **Done:** Story is deployed to production.

There are some other states:

- **Not Doing:** Stories to be revisited later.
- **Help Wanted:** Random one-off tasks that don’t make sense in the context of the dev process (but should be documented with a spec).
- etc...

Let’s get into the detail and talk about the tools we use to put this into action.

---

![](https://11tx7b411ycc3zja3v2vhqz9-wpengine.netdna-ssl.com/wp-content/uploads/2015/07/paradox-of-choice-620x469.jpg)

```
...
```

# Ironing your Waffle


## Estimating and poker
We're big on tracking velocity so we can plan the best iterations and deliver quality software. It helps whenever a developer who will work on wants to work on a ticket to use the `point estimation` feature in the Waffle.

When adding point, be sure to assign based on total complexity:

- `1` is easy. 10-50 minutes
- `2` is more complicated, perhaps 1hr to 3 hours. 
- `3` is complicated and a half day is very likely. 
- `4` is complicated and about a half day, perhaps more.
- `8` is at least a full day
- `13` is several days