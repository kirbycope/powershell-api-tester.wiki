**Background**
About a year ago I was worked on a project where we had to write a RESTful API from the ground up in Node. After the first few controllers, manual testing become quite tedious and labor intensive. One of the biggest rules in SQA is “automate what you can”. So, once we had a few endpoints solidified to match the RESTful pattern, I got to work. It took about 8 hours to come up with this automated testing solution and it saved countless hours of manual QA and tickets bouncing back-and-forth between QA and DEV (because they didn’t have unit tests). I put the solution on a VM that anyone working on the project could access, modify, and run. Let’s get started with API Testing Using Powershell.

**Why Powershell?**
I wanted to use the HttpClient from .Net 4.5 that I used in a lot of previous projects. The devs I was working with were MEAN and LAMP stack proficient, so I had to be sure to “Keep It Stupid Simple” and be sure to comment.

**The Setup**
As previously mentioned, I use the HttpClient (System.Net.Http.dll). I also import the JSON.Net (Newtonsoft.Json.dll) library to parse the JSON response from the RESTful API. In the project you’ll also see a .CSV file (check it out on GitHub). The CSV file is what makes this a data-driven testing solution that is easily updated and read by both machine and man.

**The Code**
You can view/fork the code from my GitHub project. You’ll need Powershell to run it, but I highly recommend using Powershell ISE. I am not going to copy+paste the code like in my other posts but rather I will explain it at a high-level.

**What’s Going On**
1. Get the Present Working Directory (pwd) and save it for the next few steps
1. Import the .dll files (see “The Setup” above)
1. Set the BaseUrl, so that only the endpoints need to be specified in the .CSV file
    * This allows you to easily switch environments
1. Create a new instance of the HttpClient
    * This will hold your session, so that you can log-in with one test and then do some call that requires a valid session afterwards
1. Import the .CSV file
1. Parse the .CSV file using a foreach loop
    1. Create an error array
    1. Create a description of the current test (row of the .CSV)
    1. Build a request with the given data
        * If the Method is PUT or POST, then add the body content
    1. Send the request and save the response
    1. Save the response’s status code
    1. Save the response’s content
    1. If the expected status code does not match the response’s, then we add that error message to the error array
    1. If the error array has any length, then we print out an error (with red text-color)
        * Else, print out a success message (with green-text)
    1. If there is a comment in the .CSV file’s current row, then print that out (with gray-text)