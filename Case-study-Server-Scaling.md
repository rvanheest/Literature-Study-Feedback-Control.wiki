#Server Scaling
While creating a cloud application that is based on an *[Infrastructure as a Service](http://en.wikipedia.org/wiki/Cloud_computing#Infrastructure_as_a_service_.28IaaS.29)* architecture, you have a number of things to deal with. First of all, your system should run with as less human intervention as possible. This means that you have to implement some smart algorithms to get a good performance. Your customers will send you jobs to be executed and don't like to wait a long time for their results. Therefore you need to lease and release virtual machines 

* **Automation:** the application has to work without human intervention.
* **Elasticity:** adding to and removing virtual machines from the resource pool managed by the application.
* **Load balancing:** allocating submitted jobs to certain virtual machines from the resource pool.
* **