# AWS-CICD-Apache-App

On AWS

 Steps:

- create new pipeline (AWS CodePipeline)
    - choose build custom pipeline

- source : Use github
    - connect aws account with github account creating a new connection

- select webhooks as trigger point

- build stage (AWS CodeBuild) : call buildspec.yml file

- deploy stage (AWS CodeDeploy) : elasticbeanstalk (PAAS)
