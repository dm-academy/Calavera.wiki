This is an evolving wiki page to document the design decisions being made with Espina. 

There is still not a lot of guidance on best practices for deploying DevOps pipelines. (If you know of resources, please drop me a line). 

I am balancing the desire for simplicity (doing the simplest thing that could possibly work) versus wanting VMs that are tightly cohesive. In this case, we could run the actual build job on the same machine that runs the Jenkins master - in fact, this is the assumption made in various Jenkins documentation. However, we also need Git and a package repository. Those plus all the build tools (e.g. Ant and eventually Maven, etc) and also the capacity required for complex builds leads me to start immediately with a Jenkins master-slave architecture. 