
# **Postman  **is a popular collaboration platform for API development and testing. It provides a user-friendly interface that allows developers to make requests to APIs and receive responses .

**API Testing**: Postman simplifies the process of testing APIs by providing a powerful interface for sending different types of requests, such as GET, POST, PUT, DELETE, etc. It allows developers to easily set request headers, parameters, and payloads, and view the responses in a structured and organized manner. This helps in identifying and fixing issues or bugs in the API early in the development cycle.

Overall, Postman is a powerful tool that simplifies API development, testing, and collaboration. It offers a comprehensive set of features to streamline the API lifecycle, making it a preferred choice for many developers and organizations.

**Below are the urls that were used in the testing**

# Create a new account for the manager , log in, log out
localhost:3000/api/createManagerAcount    
localhost:3000/api/loginManager               
localhost:3000/api/logoutManager              
***********************************************************************************************

# if** manager logged ** in ,then he can **View Applicant** and change in jobs data **(add,update,delete)**
## 1- View a list of job applications using get method
localhost:3000/api/ViewApplicants  
 
## 2- **adding **a new job using post method     
localhost:3000/api/addjob  

## 3- **Delete **a specific job according to the id of this job using delete method                       
localhost:3000/api/deleteJob/:id 
  
## 4- **update** a specific job according to the id of this job using put method                   
localhost:3000/api/updateJob/id            //update job          
localhost:3000/api/updateJobName/id        //update job name         
localhost:3000/api/updateJobAddress/id     //update job address       
localhost:3000/api/updateJobSalary/id      //update job salary        
***********************************************************************************************

# Everyone (administrator and anyone else) can do different searches and view job listings

## - View job listing
localhost:3000/api/search/ViewAllJobs 

## - Searches                             
a- localhost:3000/api/search/searchID/:id               //search by id     
b- localhost:3000/api/search/searchjname/:name          //It is required to write complete job name 
c- localhost:3000/api/search/searchJob/:letter          //It is not necessary to write the full name
d- localhost:3000/api/search/searchByaddress/:letter    //It is not necessary to write the whole word
f- localhost:3000/api/searchsearchSalaryRange/:salary   //It will show all the jobs that are within the range
***********************************************************************************************

# Applying for a job

## -Apply for a job using the job id
localhost:3000/api/Apply/applications/:job_id

## -delete, you must write the name of the person and the id of the job you are applying for
localhost:3000/api/Apply/deleteApplications/:fullname/:job_id

## -updating the information in the submitted application
localhost:3000/api/Apply/updateApplications/:fullname/:job_id

## -The applicant searches for all the jobs you apply for ,using his full name only
localhost:3000/api/searchApplications/:fullname

## -when the Applicant looking for a specific job ,using his full name and the job id 
localhost:3000/api/searchApplication/:fullname/:job_id

## View search history, (searches that a person has previously searched for)
localhost:3000/api/searchHistory/:fullname


