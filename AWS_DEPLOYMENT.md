# AWS Elastic Beanstalk Deployment – Week 6

- **Student Name:** Aditi Rishal
- **Student ID:** 77576144
- **AWS Region:** us-east-1
- **Elastic Beanstalk URL:** http://aditi-week6-calculator-env.eba-6txnnbq2.us-east-1.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://aditi-week6-calculator-env.eba-6txnnbq2.us-east-1.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes

## Reflection & Observations

### 1. How does `wwwroot/default.html` enable AWS Elastic Beanstalk health checks?

The `wwwroot/default.html` file provides a default web page for the calculator service. When default file and static file middleware are configured, the application can return an HTTP 200 OK response when the root URL is accessed.

This allows HTTP health checks to determine whether the application is responding without requiring a SOAP request. It also provides a simple way to verify that the application is running successfully.

### 2. Output of `ClientCalc` calling the live AWS Elastic Beanstalk URL

I successfully tested the deployed calculator service using the ClientCalc console application with the following inputs.

- Value 1 = 9
- Value 2 = 2

Service endpoint:

http://aditi-week6-calculator-env.eba-6txnnbq2.us-east-1.elasticbeanstalk.com/Service1.svc

The application returned the following results.

    Add(9, 2) = 11
    Subtract(9, 2) = 7
    Multiply(9, 2) = 18
    Divide(9, 2) = 4.5
    Power(9, 2) = 81
    SquareRoot(9) = 3

All six calculator operations returned the expected results, confirming that the client successfully communicated with the deployed AWS service.

### 3. Comparison between .NET 8 + CoreWCF and .NET Framework 4.8

.NET 8 and CoreWCF provide a modern, cross-platform environment for developing and hosting SOAP-based web services. They support development and deployment across macOS, Linux and Windows.

In this exercise, I developed and tested the calculator service on macOS and deployed it to AWS Elastic Beanstalk using .NET 8 on Amazon Linux 2023.

The traditional .NET Framework 4.8 is Windows-dependent and commonly uses IIS for hosting WCF services. This limits its deployment flexibility compared with .NET 8 and CoreWCF.

Using .NET 8 and CoreWCF made cross-platform development and cloud deployment more convenient.

### 4. Issues encountered during packaging and deployment

During the deployment process, I encountered insufficient disk space and security warnings related to NuGet dependencies.

I resolved the storage issue by clearing the NuGet HTTP cache and removing unnecessary installer files. I also updated the affected package dependencies and ran the unit tests.

I published the calculator service in Release mode and created the `servicecalc-eb.zip` deployment package.

Before uploading the package, I verified that both `ServiceCalc.dll` and `Procfile` were present at the root of the ZIP archive.

The application was deployed using the following configuration.

- Application name – aditi-week6-calculator
- Environment name – Aditi-week6-calculator-env
- Platform – .NET Core on Linux
- Platform branch – .NET 8 running on 64-bit Amazon Linux 2023
- Platform version – 3.13.3
- Environment type – Single instance
- Service role – LabRole
- EC2 instance profile – LabInstanceProfile
- Application version – v2

The environment launched successfully and displayed a green health status of Ok. The deployed calculator service was then tested successfully using ClientCalc.

### 5. Importance of terminating Elastic Beanstalk environments after testing

Terminating Elastic Beanstalk environments after testing is important because AWS resources such as EC2 instances and associated storage can continue consuming AWS Academy lab credits.

Removing unnecessary resources helps prevent additional costs, reduces unnecessary resource usage and supports responsible cloud resource management.

After completing the deployment and testing, I initiated the termination of the Elastic Beanstalk environment.