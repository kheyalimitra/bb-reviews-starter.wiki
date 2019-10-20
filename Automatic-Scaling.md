### 1. Overview
This feature is implemented by Team 1 Neo.

Vertical Scaling refers to increase clock frequency, memory or disk space when we have performance issue for our applications, it’s easy but limited. As sometimes we cannot improve the hardware anymore, therefore, we need to automatically increase the number of instances by horizontal scaling.

### 2. Solution
To monitor the application, we will bind an autoscaler instance to the application via policy of certain metrics. The policy will define the rules and related thresholds for increasing/decreasing instances. 
For more information, please refer to the link [Application Autoscaler Service](https://help.sap.com/viewer/7472b7d13d5d4862b2b06a730a2df086/Cloud/en-US/4ad999a0be664160a08514ba4ce6430c.html).

### 3. Implementation Details
We are using CF given autoscalar service instance and we bind that to the srv service. We will follow the steps as below to optimize the resource handling.

#### 3.1 Create Service Instance
We have created the service instance for the autoscalar.

#### 3.2 Define Scaling Policy
We have added scaling rules for metric_type like memoryutil, throughput, cpu and responsetime in a newly created field called scaling-rules.json. For more information, please refer to the link [Dynamic Scaling Policy](https://help.sap.com/viewer/7472b7d13d5d4862b2b06a730a2df086/Cloud/en-US/e6927e5af85e45f4a8a056c8662fa784.html).
And we have modified file mta.yaml to add the related dependencies for autoscalar.

#### 3.3 Bind app to the Service Instance

### 4. Stress Testing
We are using a js script for stress testing.
We are adding reviews with random values and requesting the GET response. 
So now, we have read and write requests going on. 
We have added some sleep time, for 10 ms between each request. 

Now that we have scaling policies, we can see that instances are getting added. 
Scaling down is happening when we stop the script. 



