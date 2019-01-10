I will not be describing here any specific technical details about infrastructure or how to run kube, iam assuming that you already have kube cluster up and running.

What is going to be used to deploy the solution
- Cloudscribe solution with PostgreSql Entityframework
- PostgreSql 10.6 Alpine version

1- clone this repo and build your cloudscribe docker image
`sudo docker build . -t {cloudscribeImageName}:{tag}`

2- push your docker image to your registry image, here i am using docker hub 
`sudo docker push {cloudscribeImageName}:{tag}`

Now lets setup and deploy PostgreSql
