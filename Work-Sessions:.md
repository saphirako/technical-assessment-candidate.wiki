# What is this?
I'm going to use this as a scratchpad while I go about working on the take home challenge I was sent. I'll use it to keep track of my work and what was on my mind at the time. (I figure it might be useful for folks that want to see how I work before we meet up in the interview.)

## 23 Oct. @ 15:21
Totally got pulled into an unexpected call first thing this morning and it's been non-stop all day. 😅 All PRs are officially through. A couple thoughts I had for the backend setup:

* The README mentions that certain component types have required attribute fields. We probably would want to have some sort of enforceable sub-type. Right now, we're just validating the key-value pairs match the stated shape the README provides (eg. `attributeX`). I didn't mention this explicitly when working with my agent and we might have missed this acceptance criteria.
* Solution for this would be a mapping object that states the expected shape of attributes and parse against it at ETL-level.


## 23 Oct. @ 10:04
I think I'm about done with work for before the interview. Currently waiting for the OpenAPI integration PR to open. After that, I'll update the draft Orval PR and call it. Here's where things currently stand:

* Backend `/replacements` endpoint is implemented and supports filtering and ordering.
* OpenAPI PR implementation is underway. Currently undergoing revisions from review comments I've made.
* Orval type gen is awaiting the OpenAPI PR and then should be mergeable with minimal adjustments. (God willing!)
* Frontend is greendfield -- aside from the type gen PR, there's nothing done yet so I think that's where I'd wager we spend most of our time in the interview...
* I decided against the migration harness I mentioned in previous stream-of-consciousness update. Wayyyy too ambitious for a quick-and-dirty interview project.

## 23 Oct. @ 8:49
Alright, 1 hour and change in. Some quick thoughts:
* I've chosen SQLite for the db solution since it's a quick and dirty and allows me to move fast without needing to fiddle with the other containers.
* I added SQLAlchemy to the project to enforce a schema shape in ETL. It should also make the swagger generator easier since they have a well-supported pipeline with OpenAPI.
* The `mpn` field seems like it's vendor specific so likelihood of duplication across manufacturers seems high. (Especially with high collision format like 10 alphanumeric key.)

Next up:
* Quick migration harness in case we decide we want to go that route in the call.
* Plug in swagger on the API
* Get Orval configured in the frontend to pull the schema dynamically

I'm thinking I'll work through the frontend work in the actual session?


## 16 Oct. @ 23:08
I've forked the repo. I'm planning on using my normal PR approach to development and didn't want to inundate the interviewers with PR notifications. Plus, my review sessions could be loud notification-wise.

A couple things I've had to iron out with CARSON:
* Bazzite is an immutable OS that doesn't dig Docker. (It's opinionated for containerization and mandates Podman...)
* I've made the initial setup PR so I can start fresh on this in the next few days.

Blockers/Unknowns/Things I'm thinking about:
* ~~Currently don't have the API URL needed to pull data -- waiting on recruiter to send it along~~
* Looks like there's several avenues to go down for this assessment: backend, frontend, and data/ETL -- gonna sleep on what order I want to tackle these. Leaning toward ETL -> Backend -> Frontend

edit: While I was looking at the repo post-PR merge, I noticed the URL I was "missing" was already committed to the example file. Unblocked! 🥳