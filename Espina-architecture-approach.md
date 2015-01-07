This is an evolving wiki page to document the design decisions being made with Espina. 

There is still not a lot of guidance on best practices for deploying DevOps pipelines. (If you know of resources, please drop me a line). 

I am balancing the desire for simplicity (doing the simplest thing that could possibly work) versus wanting VMs that are tightly cohesive. In this case, we could run the actual build job on the same machine that runs the Jenkins master - in fact, this is the assumption made in various Jenkins documentation, as shown in the following integrated architecture:

![](https://github.com/CharlesTBetz/Calavera/blob/master/docs/img/Jenkins%20integrated.jpg) 

However, there are several drawbacks to this. 

First, this toolchain does need to be scalable. In general, it seems that the server upon which the actual build is done should be as clean and simple as possible, with the production technologies (e.g. Java and Tomcat) and the bare minimum of build scaffolding (in this case, Ant and JUnit). What if the second project is based on C++? Or .Net? Another concept I often use is platform specific versus platform independent. The control server needs to be independent of the specific platform concerns we see at the build level. 

We also need Git and a package repository. Those plus all the build tools (e.g. Ant and eventually Maven, etc) and also the capacity required for complex builds leads me to start immediately with a Jenkins master-slave architecture:

![](https://github.com/CharlesTBetz/Calavera/blob/master/docs/img/Jenkins%20master-slave.jpg)

Thoughts?
