# Paperweight: RPG Fueled by Microservices Architecture

###### :warning: This page is for engine developers. To read about content development, please refer to the White Paper.

This document aims to describe the technological architecture and programming practices planning to be used for development. A compilation of research will be articulated to describe what the underlying system of Paperweight will be like, so that there is a reference guide to settle future development disputes. This is the first of three stages in creating the game:
- **Hypothesis** Yellow Paper
- **Thesis** White Paper
- **Synthesis** Game Development

What is written here is set in stone for the foreseeable future. As innovative technologies become more mature, they may be adopted upon developer consensus, so long as they don't contain frameworks that are explicitly condemned throughout. Technologies on the cutting edge will be tentatively entertained whereas outdated, bloated technologies will be considered blacklisted for integration.

## Table of Contents
- [Introduction](#introduction)
- [Technology](#technology)
  - [Microservices](#microservices)
  - [Non-blocking I/O](#non-blocking-io)
- [Philosophy](#philosophy)
- [Programming Practices](#programming-practices)
  - [Staff](#staff)
  - [Repositories](#repositories)
  - [Environments](#environments)
  - [Deployment](#deployment)
  - [Hosting](#hosting)
  - [Monitors](#monitors)
  - [Unit Tests](#unit-tests)
- [Potential Future Avenues](#potential-future-avenues)
  - [Peer-to-Peer](#peer-to-peer)

## Introduction
With recent explosions in uprising software engineering conventions for web applications prioritizing non-blocking I/O and highly modular scalability, there has never been a better time to write a polished infrastructure for an application utilizing copious task and event listeners. By programming to fit these very recent conventions, a project can be made to handle a myriad of traffic while still performing at great speeds. Promises, callbacks, and asynchronous functions now allow single-threaded applications to perform better than their multi-threaded counterparts at a lower computational cost.

Paperweight is a RPG that will be centered around this infrastructure. Not only will each component of the game be split into a separate codebase so that it can horizontally scale, but every operation will be handled asynchronously to allow concurrent requests to be handled before any operation is necessarily complete. When a server is waiting for a player to perform a specific behavior, for example, it doesn't have to wait for the handshake tied to that behavior to occur in order to perform the next immediate operation. Rather, it will run tasks and then promise to run another set of related tasks afterwards, so that if a new connection is initiated in between the initial task and the promise, it can be handled in between the operations as opposed to _after_ both have been run synchronously. This makes a **drastic** difference at scale.


## Technology
### Microservices
Historically, applications have been written as monoliths. Monoliths handle everything that the application needs; there is a task for writing queries to databases, there is a task for running a web server, tasks for encryption and security, tasks for automated publishing, etc. Every time a new feature is added, it is appended to a massive codebase in an existing project. 

![Monolith](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/monolith.png "Monolithic architecture")

Originally, applications were written this way because of the mere logical conclusion that tasks pertaining to one project should be mothered by one monolithic process. As software has had decades to grow, however, these presumptions are now proved to have been large oversights. A monolithic architecture has a multitude of drawbacks. For one, it makes the application extremely unreliable. If a website has a child encryption process that undergoes a fatal error, it will simultaneously halt usability for the rest of the site, or for an event loop sweeping log files, or for a database query fetching user data. These things likely had nothing to do whatsoever with the encryption task crashing, but now the entire application will experience downtime because every service is running under the same process.

![Monolith Fatal Error](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/monolith-fail.png "Monolithic architecture under fatal crash conditions")

This is a maintenance nightmare. Writing proactive code almost becomes impossible as the application grows, because everything is lumped together and all dependent on nothing else failing, even if it's not necessary. A rowboat philosophy is employed with none of the benefits: if a "rower" doesn't do his part correctly, it severely affects the rest of the group - yet at the same time, if the rower does a great job, it doesn't affect the group at all, because the operations each rower is performing aren't necessarily inter-dependent in the first place.

Monoliths can also disrupt developer workflow. Due to high levels of dependency throughout the application, changing one module may affect another, requiring all developers to have a relative understanding of all parts of the _entire_ application. This is simply unfeasible at scale, and will lead to developers writing bugs due to unforeseen links between operations.

For some time, the community of software developers have now embraced widespread adoption of APIs, which remedy some of these problems. APIs centralize operations for child applications providing a separation of duties, allowing applications to fail gracefully during unexpected behaviors. If a call made to `POST /auth` on an API crashes that API, the API will simply respond with a `500` response code, while the application calling it remains perfectly healthy. It also effectively siphons off unrelated codebases to streamline debugging as it's more clear where the problem was caused.

![API Monoliths](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/api-monolith.png "Monolithic architecture improved with APIs")

However, this is not an end-all because it isn't modular enough. Instead of one monolithic application, there are now simply two, meanwhile the original application likely still has dozens of potentially non-dependent services to execute that will all fail if one does.

Microservices split up a monolithic application into separate applications or nodes based on just one service. With our previous web application, we now have an entirely separate application that purely does encryption, an application for each sub-domain or endpoint on the site, and an application that sweeps logs into a separate folder. This way, if the encryption task fails for `auth.example.com`, it won't crash `portal.example.com` insofar as the latter was not dependent on the former.

![Microservices](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/microservices.png "Microservices architecture")

Ideally, microservices are as independent as possible. It should be a rare occurrence that a microservice calls a cousin microservice to perform an operation; doing so would be falling back into the bad habit of a building a monolith. If this is necessary, the application should expect the other to fail, and not halt user experience if a desired response was not received.

Scaling is also very simple with microservices. Each application can now have its own dedicated host, utilizing horizontal scaling instead of just vertical scaling, which is exponentially more powerful, as each time a horizontal scale occurs another instance may also be vertically scaled.

![Horizontal scaling](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/horizontal-scaling.svg "Horizontal scaling is more powerful than vertical scaling")

### Non-blocking I/O
If you are new to this concept, Ryan Dahl, the founder of node.js, explains it very well in his [original presentation](https://www.youtube.com/watch?v=ztspvPYybIY).

## Philosophy
1) **Immersiveness** The game needs to have a transcendent quality that consumes the player instantly. 
2) **Punctuality** Content needs to not have quirks or bugs on production, no matter how small. Thorough review and testing is a must for every feature addition.
3) **Performance** Paperweight needs to scale linearly in loading times at a target growth rate of zero as adoption increases. Consolidating the needs of the game into microservices in conjunction with handling each microservice with a load balancer that automatically creates new instances in relation to each instance's CPU usage will effectively eradicate the need to manually scale each microservice. *This means that each application will need to use dynamic abstraction to dictate decision-making, so that multiple instances of the application behave as a single node.*
4) **Patience** Things worthwhile take time. Calm the hell down.

## Programming Practices
###### :bell: Staff roles will be mentioned in this section. See [Staff](https://github.com/narrow-node/project-guidebook#staff) in the Narrow Node Project Guidebook. 

### Repositories
Repositories will be written in [node.js](https://nodejs.org) and held to the conventions outlined in [nodebestpractices](https://github.com/i0natan/nodebestpractices).

Each repository is a microservice. Repositories will be split up into the following:
- [`paper-portal`](https://github.com/narrow-node/paper-portal)
- [`paper-forum`](https://github.com/narrow-node/paper-forum)
- [`paper-world`](https://github.com/narrow-node/paper-world)
- [`paper-cli`](https://github.com/narrow-node/paper-cli)
- [`paper-monitor`](https://github.com/narrow-node/paper-monitor)

Please read their respective READMEs for more information about any of them. `Developers` are encouraged to specialize on just one repository so that they can understand the infrastructure very well, without having to learn the complete scope of the entire game.

### Environments
Each microservice repository will contain three branches:
- `master`
- `staging`
- `development`

The `master` branch runs the production worlds, `staging` is for the `QA` team to test new features, and the `development` branches contain hotfixes of recent changes.

A merge can never occur from `development` to `master` or backwards down the list. The only merges that can occur is from `development` to `staging`, and then later `staging` to `master`, but a single merge from `development` => `staging` => `master` is never allowed. 

An `Owner` must approve a merge to `master` on any repo.

`Developers` are encouraged to host their local cloned repository of `development` using a LAN client such as [Hamachi](https://www.vpn.net/) before pushing changes to the branch.

### Deployment
Every production microservice instance will automatically restart for ~thirty seconds every 24 hours during the hour that has the lowest amount of traffic. The worlds will have an automatic countdown indicating that a system update will take place so that players are aware the servers will be restarted. This will be done two-fold:
1. To ensure the microservices continue to run with low memory and thus quickly
2. To run accountability checks before restarting

![Auto-deploy microservices](https://github.com/narrow-node/paperweight/blob/master/wiki/R-D/diagrams/daily-deployment.svg "Deployment will auto-occur during low traffic hours")

One of these accountability checks will be to attempt to pull any changes from its repository's `master` branch. This ensures that if an update pack has been approved for `master`, it will automatically be integrated within the day. If an update has occurred after the restart, the world will automatically broadcast a link to a list of the new features to all players logging in for the first time since the update.

Some, but not all of the other accountability checks will include:
- Renewing any SSL certificates if they are expired (expires every three months)

### Hosting
Each repository will be run on the cloud. The following repositories will each have their own load balancer:
- [`paper-portal`](https://github.com/narrow-node/paper-portal)
- [`paper-forum`](https://github.com/narrow-node/paper-forum)
- [`paper-cli`](https://github.com/narrow-node/paper-cli)

Each load balancer will employ auto-scaling when the instances being run behind the balancer reach a CPU usage target range of 25-80%. This means that if there are two instances running [`paper-portal`](https://github.com/narrow-node/paper-portal) at a CPU usage of 15% each, one instance will be dropped. Whereas if that one instance suddenly spikes to 90%, an instance will automatically be spun up in conjunction with it. This ensures that:
1. The economic cost will never exceed more than what is being used
2. The performance will not suffer under heavy traffic load 

Unfortunately, since the world server [`paper-world`](https://github.com/narrow-node/paper-world) preserves state, it likely cannot be run off of a load balancer. For it, a new instance will be manually created for each world. Once it is determined how many players [`paper-cli`](https://github.com/narrow-node/paper-cli) can render on the screen at once, the respective CPU/RAM/Bandwidth the world server is using will be referenced. These target usages will then become the template for the specs of each instance that the worlds will be running on. Then, the world servers will have a limit of the amount of players they can support while still performing well.

### Monitors
Each microservice will be run with npm's [forever](https://www.npmjs.com/package/forever) to ensure the application is always running. If the application undergoes a fatal crash, forever will restart the application at its most recent stable state.

The instance that each microservice is running on will have a custom built monitoring application (see [`paper-monitor`](https://github.com/narrow-node/paper-monitor)) ensuring application health and logging things such as CPU usage every 5 minutes.

### Unit Tests
Before any push occurs, systematic, consistent [unit testing](http://softwaretestingfundamentals.com/unit-testing) should be employed:
- Test each feature at least once since your last push
- Run [`ESLint`](https://eslint.org/docs/user-guide/getting-started) to ensure all code aligns with the repository's preset conventions
- Perform a quick load test with npm's [`loadtest`](https://npmjs.com/package/loadtest) to test performance

## Potential Future Avenues

### Peer-to-Peer
In the current 5-10 year time frame, cloud computing technology is likely the best option for overall user experience. Paperweight may eventually be run on a peer-to-peer network utilizing blockchain technology once their frameworks become more mature. This would actually be better for scale, since the players using the game would be hosting exactly what they are costing the rest of the network. This is perfectly precise scaling. Since it would also be a truly serverless architecture, the economic cost of maintenance for the `Owners` would effectively be reduced to nothing. Deployment on that sort of platform, however, would become seemingly impossible.