This journal details the decisions I made, the tests I conducted, the observations recorded, and the directions I took while building out an API for Project Greenfield.

# Objectives

- [x]  Transform the existing application data and load it into the database
- [x]  Containerize application for later deployment in AWS
- [x]  Design and build an API server to provide data to the client in the format specified by the API documentation
    - [x]  Define API routes and 5 architecture layers: app → routes → controllers → model → persistence
    - [ ]  Figure out and optimize SQL implementation details for queries
    - [ ]  TESTS!
- [ ]  Optimize your individual service by analyzing query times and server responses
    - [ ]  All read queries should run in under 50ms, ideally 10ms
    - [ ]  Deploy and scale this service to support (a minimum of) 100 requests per second on EC2 using a t2.micro instance.
    - [ ]  Stretch goal of 200 and up (might need to add second t2.micro instance)
- [ ]  Deploy your service and integrate it successfully with the FEC web application
- [ ]  Measure and improve the performance of your service at scale
- [ ]  Work as a team and scale your application's architecture to support loads up to tens of thousands of requests per second.