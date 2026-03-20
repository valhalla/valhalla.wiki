In the following sections, we'd like to describe a bit better what we expect from applicants and what applicants can expect from us (and what not). Anyone wanting to engage with our project for GSoC 2026 should read and follow this document carefully.

Before you continue, take a moment and read [this comment](https://github.com/valhalla/valhalla/pull/5979#issuecomment-4100622321) for one of the maintainer's perspective on GSoC.

## The project

You can find some more information on the [OSM GSoC](https://wiki.openstreetmap.org/wiki/Google_Summer_of_Code/2026/Project_ideas) page. Please refrain from PRs which clearly solve (parts of) the project idea before being selected as the successful GSoC candidate.

For questions or general inquiries, please use valhalla.gsoc at gmail.com.

## The process

An ideal candidate does:

1. Learn about OpenStreetMap as a whole. Create an account and do some mapping in your local area. Specifically focus on roads and their attributes. After all, this is a routing project.
2. Get to know the Valhalla project by building it locally (no Docker!), set up a proper C++ development environment in your preferred IDE and use the available documentation to build a graph for your favorite city or region.
3. Tackle **one** open issue or, even better, create an issue yourself with stuff you think would be great to have, such as improving documentation. Clearly state that you want to fix the open issue and we'll assign you. If we don't hear anything from you in 3 days, you'll be unassigned and it's given to the next candidate. Also, see [Rule 1](#rule-1-leave-us-alone) and [Rule 2](#rule-2-dont-be-fancy).
4. Let us know when you think your PR is ready for review. This is a critical point for us, as it shows how you did what without our intervention. 
5. If you're still there, congrats! Though that's not the final pass to being selected. You'll still have to write the full project proposal. We recommend handing in the proposal as early as possible so there's enough time smoothen out the rough edges with our support. Plan realistically: there's only around 10 weeks and it's at minimum a 50% job.

## The rules

You, a student or someone else with a lot of time, want to know how you could wiggle your way into this GSoC project. Good on you!

However, do note, this is open source and as most open source projects, it's entirely run by volunteers who sacrifice (most of) their time unpaid. Thus we have some rules, mostly to protect ourselves. So be nice!

#### Rule 1: Leave us alone!

We’re a small voluntary team with plenty of work to do already. So really, really don’t waste our time asking silly questions. This is not school. Go through the usual checklist and be your own troubleshooter. That inner monologue is actually part of the learning process.

Then, if you are still stuck, do ask, and clearly **show what you tried**. "XY is not working, need help!" will **not** get you anywhere.

During the pre-selection period, i.e. until the end of point 3 in [the process](#the-process), we won't engage much with you. We expect you know how to help yourself, it's part of the selection process for us.

#### Rule 2: Don't be fancy!

If open source was a phone, we prefer the [Nokia 6210](https://en.wikipedia.org/wiki/Nokia_6210) (yes, we're that old!) over the newest iPhone. The former will still run on the first battery charge after the latter's screen had to be replaced 4 times. Low maintenance is the goal. Internalize that. Be simple, do what everyone actually needs: fix bugs, improve coverage, increase efficiency. Make us happy.

#### Rule 3: Mark AI contributions (or the lack of it)!

**Any PR** needs to include a note about AI, even if there was absolutely no generative AI involved. And we mean _generative_. If you use explorative AI to better understand the code base, that's exactly the right thing to do, and not at all noteworthy.

PRs that do include AI generated content, may that be in code, in the PR description or in documentation need to **clearly mark the AI-generated sections** as such, for example, by mentioning all use of AI in the PR description.

Note, that we will **strongly prefer** non-AI generated PRs/applications!

#### Rule 4: Include actual proof!

Include proof that you ran the generated code on an actual installation of Valhalla. Adding and executing tests will not be sufficient. You need to show that the code actually solves the problem the PR claims to solve.

#### Rule 5: Mark PR as GSoC contribution

This should be really obvious but is in > 90% of the PRs not being done: just include a simple line in your PR description to let us know your contribution is with regards to GSoC.

---

If any of these rules are violated we may either ask to adhere to them or close the PR without right away. That will also happen if we have strong indicators that we're being lied to (e.g. when explicitly noting _no_ generative AI usage).

Good luck!

#### Acknowledgements

Thanks for the inspiration by [Lonvia's GSoC Announcement](https://wiki.openstreetmap.org/wiki/User:Lonvia/GSoC_2021_Nominatim_Projects) and [Kiwix](https://www.kiwix.org/en/a-5-1-2-steps-guide-to-being-a-top-gsoc-applicant/).