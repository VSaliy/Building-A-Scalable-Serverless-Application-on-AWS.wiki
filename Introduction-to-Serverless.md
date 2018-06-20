* What does it mean to be serverless
* Introduction to Lambda
    * A serverless compute service that runs your code in response to events
    * Underlying compute resources managed for you
    * Stops and starts in milliseconds
    * Pay only for the time your code takes to execute
    * Compare to Traditional Infrastructure
        * Weeks - On-Premise 
        * Minutes - Amazon EC2
        * Seconds - Containers
        * Milliseconds - AWS Lambda
    * Working with Lambada flow:
        * Define - An Event, The Code
        * CPU, Network, and IO are provisioned in proportion to the amount of memory you allocate to your Lambda
        * Amazon launches a new Lambda for each event that occurs up to youur concurrency limit
        * Default is 1000 concurrent executions
        * Lambada is designed to run reactive code
        * Supports Java, Python, C# and NodeJS
* Introduction to API Gateway
    * A fully managed secure endpoint fir your APIs
    * Used to call or invoke other services
    * Define your APIs and what you want to happen when theyțre called
    * Think of it as a fully managed, serverless API server
    * Only pay for calls made to APIțs - no fixed prices
    * Posible to integrate with Amazon CloudFront
    * Provides traffic management features like throttling and selecting caching
    * Visualise traffic using integrated monitoring and metrics
    * Define APIs in standard formats like swagger

* NodeJS example
* API monitoring
* Tweaking the performance of our API
