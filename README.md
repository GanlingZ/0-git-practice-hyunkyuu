# Controlling the Rollout of Large-Scale Monorepo Changes
[Link to Uber Engineering Blog](https://www.uber.com/blog/controlling-the-rollout-of-large-scale-monorepo-changes/).

Change in all services by single commit on Monorepo could be effective but risky at the same time, as the article mentions. Continuous Deployment (CD) even lets changes go live automatically. Since a bad commit can harm many microservices and cause negative effects, especially at companies with numerous microservices like Uber, cross-service orchestration sounds like a great approach to managing a monorepo precisely and safely. This is how it works:
1. Rank the services from tier 0 (the most important) to tier 5 (the least important).
2. Apply the update to the less important services.
3. If things look good, more important services follow.

With the goal of finishing the rollout to all services within 24 hours, Uber simulates deployments to test how long the process will take. If it deploys too fast, safety is at risk. If it deploys too slowly, new features are delayed. Uber uses data to optimitze the safety and the speed.


**Pull request message**
What I found interesting is that it breaks done how Uber's software works precisely in the software engineering level but not the user level, and it provides sufficient number of graphs to explain themselves. 
-Ganling Zhou-
