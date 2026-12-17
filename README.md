# Real-Time Collaboration on Building Models

Team project at the Chair of Intelligent Technical Design, Bauhaus-Universität Weimar (March 2024).

When several people work on the same building model, changes made in one system need to reach the others quickly and accurately. This project builds a client-server framework that sends model changes as **SPARQL update queries, serialised to XML and sent over TCP**, so that RDF building data (based on IFC) stays in sync between systems.

## How it works

1. **Query generation (System 1):** detects a change in the source model, such as a renamed entity, a new entity or a new property set, and turns it into a SPARQL update query.
2. **Serialisation and transfer:** the query is serialised to XML and sent to the receiving system over TCP.
3. **Data processing (System 2):** listens for incoming updates, deserialises the XML and applies the query to its RDF database. Connected clients are notified when the model changes.

## Contents

| Path | What it is |
| --- | --- |
| [`Query Generation System (System 1).cs`](<BIMRT Project/Query Generation System (System 1).cs>) | Builds SPARQL update queries from model changes |
| [`Data Processing System (System 2).cs`](<BIMRT Project/Data Processing System (System 2).cs>) | Receives, deserialises and applies updates |
| [`Target Systems.cs`](<BIMRT Project/Target Systems.cs>) | Target system logic |
| [`wall-standard-case.ttl`](<BIMRT Project/wall-standard-case.ttl>) | Sample RDF (Turtle) building data, before and after an update |
| [`Test codes/`](<BIMRT Project/Test codes>) | Test queries and outputs for add, update, move and delete operations |
| [`BIMRT_Project_Report.pdf`](<BIMRT Project/BIMRT_Project_Report.pdf>) | Full project report, including team members |
| `*.pptx` | Project presentations |

## Tools

C# · .NET · dotNetRDF · XBIM · SPARQL · RDF/Turtle · IFC · XML serialisation · TCP sockets
