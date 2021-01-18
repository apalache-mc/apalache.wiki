# Apalache Meeting Log

**Sticky note (do not move):** Let's keep it simple. The meeting agenda and
notes go in this file. The updates to this file are made via GitHub pull
requests. By doing so, we make sure that:

 - All team members have a chance to see the updates, via the GitHub interface,
 - All team members may add their points to the agenda and meeting notes,
 - We use the tools that we master (our text editors and GitHub),
 - We do not have to transfer the common knowledge between email, notion, roam,
   google docs, or whatever comes next.

## 18.01.2021 -- Standup

### Last week

- Jure: Working on manual on assignments and actions
- Igor: Landing multi-core + manual
- Shon: Release pipeline

### Topics

- Igor: We'll need to run integration tests with our different different model checkers
  - Shon: Let's make sure those are exposed via feature flags we can toggle from the CLI, via environment variables, then we can just run the integration tests in a build matrix with the different env-vars set.
- Andrey: Needs [#191](https://github.com/informalsystems/apalache/issues/191) and [#79](https://github.com/informalsystems/apalache/issues/79) for MBT.
  - How urgent? Not currently blocking, but the promise of MBT is somewhat stifled until these are landed.
  - Igor: We'll plan to get to these in Feb.
- Igor: Traffic to our repo is up.
  - See https://github.com/informalsystems/apalache/graphs/traffic
  - Seems to correspond to our release announcement, so let's do more of that.
 
### Action items

- [ ] (Igor) Open issue for integration test matrix
- [ ] (Shon) New release with breaking fix by EOD
- [ ] (Jure) Add changelog entry for breaking fix

### This week

- Jure: Bugfixes and refactoring
- Igor: Sequential model checker + type checker
- Shon: Finish release pipeline, then focus on benchmarks

## 04.01.2021 -- Strategy Meeting 

 Agenda (Igor):

   - intro Vitor
   - post-holiday chat
   - releases:
     - weekly releases
     - two editions: community (feedback) and privacy (no feedback)
     - how to highlight major releases?
   - January iteration:
     - what shall we include?
     - what are the high-level goals?
   - document the process

## 10.12.2020 -- Strategy Meeting 

### Action items

- [x] Move meetings notes to the wiki (@shonfeder)
- [x] Start an Apalache twitter account (@shonfeder)
    - We decided to communicate through the informal account for now
- [x] Add PR template to remind contributors to...
    - add tests
    - add documentation
    - update release notes
- [x] Implement a weekly release cadence (with stable releases cut whenever it
      makes sense due to feature-set)
- [x] Plan for an alpha quality release for March
- [x] Write up plans for dev process going forward:
- [x] Schedule monthly strategy meeting (invite Andrey)

### Discussion

- Meetings:
    - Be more disciplined about holding weekly stand-ups
    - Hold monthly strategy meetings
    - Keep meetings notes in github wiki
- Dev process
    - Reduce WIP and focus on finishing features in progress before starting new
      work items.
      - Let's keep each other accountable on this
    - Let's break up issues into smaller pieces when we can
      - Will help lead to smaller PRs
      - Will help reduce WIP
    - We need regular backlog grooming
        - Will do async before monthly strategy meetings
    - Only have two milestones active at a time -- we'll use these to track our
      velocity:
        - One for the work currently in process during the month
        - One for the work planned for next month
- Releases
    - Process
        - Weekly releases
        - Increment the version number to fit the content of the release
    - Aim for an alpha quality release in April
        - Stable type checker
        - Assignments fixed
        - More extensive testing
        - Fill in gaps in manual
- Work items
    - Try a non-smt based type type inference? (@Kukovec)
- Outreach
    - Start tweeting info and updates

### Agenda

*Please add your ideas!*

Igor:

  - What we do well:
   - tactical planning: github issues, bugfixes
   - peer-reviewing
   - the infrastructure has improved a lot thanks to @shonfeder
   - research prototypes

  - What we do not do well (shame on me):
   - no well-defined strategic planning (hey, it was a research project!)
   - our milestones are more like features:
     - the deadlines in the milestones are never met (because our milestones
       are not milestones)
     - due to the nature of our project, many features need 1-2 months of work
     - there are a lot of interdependencies between different features,
       so our milestones are creeping
     - see the [new features](./features.png)
   - new features are hard to merge, sometimes, breaking the builds
   - need for more systematic and automatic testing of new features: they should come
     with unit tests and integration tests
   - We do "move fast and break things", but we never know when the tool is
     stable enough to cut a relase
   - Hard to cut a release, as `unstable` accumulates the code of the partially
     implemented features

  - As we are doing more engineering now, we have to define and codify our
    engineering process:

   - we need to formulate (and document) a common understanding of:
     - how we organize large chunks of development
        (merely introducing a milestone does not help)
     - how we test new features
     - how we check test coverage of the new features
     - how we test bugfixes and collect regression tests
     - how we merge new features without stepping on one another's toes
     - how we integrate all above in the github infrastructure

   - our project has a heavy research component:
     - the techniques are documented in the research papers
     - as a result, it is hard to understand several modules by just reading the code
     - new techniques are first implemented as research prototypes and are
       made stable with time

   - we should pick the best practices from the processes that suit our
     project.  The planning-oriented processes seem to be very heavy on
     form-filling, e.g.,
     [TSP](https://en.wikipedia.org/wiki/Team_software_process) and the
     [introduction in
     TSP](https://www.oreilly.com/library/view/introduction-to-the/9780321579294/).
     Agile processes seem to be to fragile for developing a compiler-like tool.
     We should pick the best practices from both. For instance, I am developing
     new code with
     [TDD](https://en.wikipedia.org/wiki/Test-driven_development).

   - we should extract useful HOWTOs from the known processes: planning, structuring
     development cycles (features, milestones), doing meetings, measuring
     enchancements (e.g., in unit and integration tests).

   - we should avoid
     heavy bureaucracy, e.g., we should not waste our time on filling time
     sheets (though it is a good idea to personally track your time).

   - we should avoid writing a survey on all available development processes.
