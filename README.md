# Oscar Salcedo

**Systems engineering · Technical leadership · DevOps and platform engineering**  
Madrid, Spain

I started in software development in 1998. Since then, I have built and operated banking software, led technical projects, coordinated international support teams, and founded CHOMS Master. Today I apply that experience to running Linux and Kubernetes infrastructure and delivering my own applications.

## From banking systems to Kubernetes

At **Banesco**, I progressed from systems analyst to project leadership. I directed the migration of Visual Banker from OS/2 to Windows and moved transactional communications from SNA to TCP/IP. I wrote scripts to carry changes across both versions during the transition and led a staged pilot that grew from one to 15 branches. I also used IBM Tivoli for software distribution and automated the collection of workstation crash logs with REXX.

I led the technical and functional adaptation of Visual Banker for Venezuela's currency redenomination. By concentrating the change in the numeric read path, the team limited the scope of changes across the application. In a separate performance improvement, I batched records returned by IBM iSeries to reduce network round trips on customer lookups.

In Spain, I worked as a **senior consultant at everis** on functional analysis for Telefónica and Metro de Madrid. At **PowerJava / LeverIT**, I worked on a wholesale banking project for ISBAN and later directed technical support for an endpoint administration product, coordinating service desks in Colombia and Mexico with the development team in the United States.

## Selected projects

| Project | What I built or operated |
| --- | --- |
| [CHOMS Platforms](https://github.com/ChomsMaster/CHOMS-HOMELAB) | A self-hosted, three-node K3s platform with shared ingress, identity, persistent storage, metrics, and logging. The repository documents architecture, operational evidence, and recovery procedures. |
| [CHOMS Project Manager](https://github.com/ChomsMaster/CHOMS-HOMELAB/tree/main/apps/choms-project-manager) | A project planning application with REST and MCP interfaces. I deployed it on Kubernetes with a dedicated PostgreSQL workload and verified data persistence across a release update. |
| [CHOMS Memory](https://github.com/ChomsMaster/CHOMS-HOMELAB/blob/main/docs/operations/CHOMS_MEMORY.md) | An internal memory service with separate MCP deployments for Codex and Hermes, backed by Cognee and PostgreSQL. |
| [CHOMS Master website](https://chomsmaster.com/) | The business website for CHOMS Master, deployed on the same Kubernetes platform. |
| CHOMS BoardView and CHOMS-Bios | Tools developed around electronics repair workflows. My BoardView work includes board-file compatibility, regression testing, and Linux packaging. |

## CHOMS Master

I founded CHOMS Master around board-level electronics repair and IT consulting. My workshop work includes fault diagnosis, short-circuit repair, and component-level rework on computers and Apple devices. I also produce [technical videos](https://www.youtube.com/@ChomsMaster) and use market research to inform how I present and price repair services.
