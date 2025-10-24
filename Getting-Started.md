
[kube-docs-concepts]: https://kubernetes.io/docs/concepts
[kube-reference-kubectl]: https://kubernetes.io/docs/reference/kubectl
[kube-quick-reference]: https://kubernetes.io/docs/reference/kubectl/quick-reference


[okd-io]: https://okd.io
[okd-project]: https://github.com/okd-project/okd
[okd-working-on-projects]: https://docs.okd.io/4.18/applications/index.html
[okd-create-a-quickstart]: https://docs.okd.io/latest/web_console/creating-quick-start-tutorials.html

[rhocp]: https://www.redhat.com/en/technologies/cloud-computing/openshift/container-platform


1. What is the Tampa Devs Cloud based on?  
   The Tampa Devs Cloud is based on an upstream project called [Open Kubernetes Distribution OKD][okd-io]

2. Is there an Enterprise version of OKD?   
   Yes there is, the Enterprise version of OKD 
   is [Red Hat Openshift Container Platform][rhocp]  

3. Okay, I have no idea how to use kubernetes or even OKD, how do I get started? 

   This is a great question, the best path to get started depends on the preferred method of learning

   1. Via documentation?  
      a. [kubernetes | basic concepts][kube-docs-concepts]  
      b. [OKD | Working on projects][okd-working-on-projects]  
   2. Via AI chat providers?  
      a. Ask questions like "How do I run a database in OKD"   

<img align="center" width="898" height="526" alt="image" src="https://github.com/user-attachments/assets/abda78eb-5a8c-4115-b7bc-e5ae4eb244f0" />


4. What is the difference between Kubernetes,OKD or Openshift?  
   
   At the core you have Kubernetes, which provides the engine to cluster together highly available applications. OKD and Openshift are a Kubernetes distributions that are used to manage Kubernetes clusters.

5. Where Can I find the install tools?  
   
   Once you login to the console, look at the top right hand corner, select the question mark and a drop down box will appear.  

<img alt="image" src="https://github.com/user-attachments/assets/3c7a3093-fa7d-4099-a55e-3a6f7f914816" />

In the next screen select the hyperlink for the OC binary appropriate for you operating system.  

<img align="center" alt="image" src="https://github.com/user-attachments/assets/186b7350-3181-4e24-9df0-e584a057fc05" />

But you can also use the `kubectl`as described in [reference/kubectl][https://kubernetes.io/docs/reference/kubectl]and [kubectl Quick Reference][kube-quick-reference]. 

6. How do I contribute? 
   There are a couple of different ways to contributes
   1. Mostly by using the platform, and contributing to the [upstream OKD project][okd-project]
   2. As you learn how to do things and want to share that information, you can create a [quickstart][okd-create-a-quickstart] then submit a pull request to be added to the Tampa Devs Cloud.
