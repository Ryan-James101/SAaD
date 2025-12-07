# Selection of Architectural Style:

## Context and Problem Statement

The first decision to be made concerns the Architectural Style to be employed in the proof-of-concept's development phase. This will have significant impact on what will be chosen for the project going forward, such as programming languages, Architecture and the Application's Interface design.

## Considered Options

* Client-server
* Service-Oriented
* Monolith

## Decision Outcome

Chosen Option: Monolith.
-Monolith was chosen because it's ease of creation/deployment makes it an ideal architecture style for the proof-of-concept thanks to its ease of testing, deployment and construction. Service Oriented is far too complex to be worth it for the time provided and Client-Server results in more difficulty for deployment, making the benefits of the two competing styles not worth it for this project.

* This decision is beneficial as now that an Architectural style is chosen more critical decisions can now be made, such as the language of choice to develop the system with.
* However, some drawbacks include a lack of service usage, which means there is likely more to be built under a monolith than if Service-Oriented was used instead.
