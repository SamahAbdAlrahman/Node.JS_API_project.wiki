# explain the code :
**//sets up a basic server using the Express framework in Node.js**
 
var express = require('express');

var mysql = require('mysql');

var cors = require('cors');

var bodyparser = require('body-parser');

var app = express();

var x = 'f';

app.use(cors());

app.use(bodyparser.json());


app.listen('3000',()=>{

    console.log('server is running....');
})





**// mysql database connection **

var db = mysql.createConnection({

    host:'localhost',

    user:'root',

    password:'',

    database:'apicrud'
});

**// check db connection** 

db.connect((err)=>{

    if(err) throw err;

    else

    {
        console.log('database connected ....');
    }
});


**// REST API CURD**

app.get('/api',(req,res)=>{
    res.json('Api working');
});


    **// sign up manager **

    app.post('/api/createManagerAcount',(req,res)=>{

        let sql = ` INSERT INTO manager(mid,mname,mpass)
                    VALUES('${req.body.mid}','${req.body.mname}','${req.body.mpass}')
                   `;

      **  // run query **

        db.query(sql,(err,result)=>{

                if(err) throw err;

                res.send('Account created successfully');
        });        
    
    
    });

**// Login manager**

app.post('/api/loginManager', (req, res) => {

    console.log(req.body);
  
   ** // SQL query**

    let sql = `SELECT * FROM manager WHERE mname= '${req.body.mname}' AND mpass = '${req.body.mpass}'`;
  
    **// Execute the query**

    db.query(sql, (err, result) => {

      if (err) throw err;
  
      // Check if the manager exists

      if (result.length > 0) {

x='t';
        res.send('Login successful');

      } else {

        res.send('Invalid credentials');

        x='f';
      }

    });
  });

 ** //log out**

  app.get('/api/logoutManager', (req, res) => {

    x='f';

      res.send('Logged out successfully');
   
  });


**// add new job **

app.post('/api/addjob',(req,res)=>{

    console.log(req.body);

   ** // sql query**
 
if(x='t'){

    let sql = ` INSERT INTO jobs(id,jname,jaddress,jsalary)
                VALUES('${req.body.id}','${req.body.jname}','${req.body.jaddress}','${req.body.jsalary}');

               `
    **// run query **

    db.query(sql,(err,result)=>{

            if(err) throw err;

            res.send('data inserted');
    });        

}  else {  res.send('you are Logged out');
}

});


**// Read data **

app.get('/api/ViewJobs',(req,res)=>{

    let sql = `SELECT * FROM jobs`;

  **   // run query** 

     db.query(sql,(err,result)=>{

        if(err) throw err;

        res.send(result);
    });
})


  ** // delete single data **

app.delete('/api/delete/:id',(req,res)=>{
    if(x=='t'){

    let sql = `DELETE FROM jobs 
                WHERE id = '${req.params.id}';

                `
 **   //    run query **

    db.query(sql,(err,result)=>{

        if(err) throw err;

        res.send('data deleted');
    });

}else  {  res.send('you are Logged out');
}
        
});



**//update all job data**

app.put('/api/update/:id',(req,res)=>{

    if(x=='t'){

        let sql = `UPDATE jobs SET jsalary = '${req.body.jsalary}', jname = '${req.body.jname}', jaddress = '${req.body.jaddress}' WHERE id = '${req.params.id}'`;

     **   // run query **

        db.query(sql,(err,result)=>{

                if(err) throw err;

                res.send('data updated');

        }) 

     } else  {  res.send('you are Logged out');
    }   
        
    })


 **// update job name **

app.put('/api/updateJobName/:id',(req,res)=>{
        if(x=='t'){

**// sql query **

        let sql = `UPDATE jobs SET  jname = '${req.body.jname}' WHERE id = '${req.params.id}';

       ** // run query **

        db.query(sql,(err,result)=>{

                if(err) throw err;

                res.send('data updated');
        }) 

    }  else  {  res.send('you are Logged out');
    }         
})


**// update address**

app.put('/api/updateJobAddress/:id',(req,res)=>{
  if(x=='t'){
    let sql = `UPDATE jobs SET jaddress = '${req.body.jaddress}' WHERE id = '${req.body.id}';

   ** // run query **

    db.query(sql,(err,result)=>{

            if(err) throw err;

            res.send('data updated');
    }) 

}else  { 

 res.send('you are Logged out');
}
    
})


**// update salary**

app.put('/api/updateJobSalary/:id',(req,res)=>{
if(x=='t'){
let sql = `UPDATE jobs SET  jsalary = '${req.body.jsalary}'WHERE id = '${req.body.id}';

   ** // run query **

    db.query(sql,(err,result)=>{

            if(err) throw err;

            res.send('data updated');
    }) 

 } else  {  res.send('you are Logged out');
}           
})



**// search with id **

app.get('/api/searchID/:id',(req,res)=>{

    console.log(req.params.id);

    **// sql query **

    let sql = `SELECT * FROM jobs WHERE id = '${req.params.id}`;

  **  // run query **

    db.query(sql,(err,result)=>{

        if(err) throw err;

        res.send(result);
    });   
    });







   ** // search with job name  **

app.get('/api/searchjname/:jname',(req,res)=>{

    console.log(req.params.jname);

    // sql query 
    let sql = `SELECT * FROM jobs

                WHERE jname = '${req.params.jname}'
                `;
   ** // run query**
 
    db.query(sql,(err,result)=>{

        if(err) throw err;

        res.send(result);
    });   
    });






app.get('/api/searchJob/:letter', (req, res) => {

    const letter = req.params.letter; 
 
    let sql = `SELECT * FROM jobs WHERE jname LIKE '${letter}%'`;
 
    db.query(sql, (err, results) => {

      if (err) throw err;

      res.send(results);

    });

   ** // if(!err)  res.send('6666666666666666');**

  });


  **//search with address**

  app.get('/api/searchByaddress/:letter', (req, res) => {

    const letter = req.params.letter; 

    let sql = `SELECT * FROM jobs WHERE jaddress LIKE '${letter}%'`;
 
    db.query(sql, (err, results) => {

      if (err) throw err;

      res.send(results);
    });

    // if(!err)  res.send('6666666666666666');

  });

**//search jop by salary range**

app.get('/api/searchSalaryRange/:salary', (req, res) => {

    const salaryRange = req.params.salary;

    const salaryValues = salaryRange.split('-');
  
    if (salaryValues.length !== 2) {

      return res.status(400).send('Invalid salary range format');
    }
  
    const minSalary = parseInt(salaryValues[0].replace('$', ''), 10);

    const maxSalary = parseInt(salaryValues[1].replace('$', ''), 10);
  
    if (isNaN(minSalary) || isNaN(maxSalary)) {

      return res.status(400).send('Invalid salary range values');
    }
  
    let sql = `SELECT * FROM jobs WHERE jsalary >= ${minSalary} AND jsalary <= ${maxSalary}`;
  
    db.query(sql, (err, results) => {

      if (err) throw err;

      res.send(results);
    });
  });




**//  apply for jobs**

app.post('/api/applications/:job_id', (req, res) => {

    const job_id = req.params.job_id;

    const { fullname, address, age, ScientificQualification, MobileNumber, email, priorExperiences, moreDetails } = req.body;
  
    let selectJobSql = `SELECT id, jname FROM jobs WHERE id = ${job_id}`;
  
    db.query(selectJobSql, (err, jobResult) => {

      if (err) {

        throw err;
      }
  
      if (jobResult.length === 0) {

        res.status(404).send('Job not found');

        return;
      }
  
      const job = jobResult[0];

      const { id: jobId, jname } = job;
  
     ** // Generate a unique primary key value**

      let selectMaxIdSql = `SELECT MAX(idApplicant) AS maxId FROM applicant`;

      db.query(selectMaxIdSql, (err, maxIdResult) => {

        if (err) {
          throw err;
        }
  
        const maxId = maxIdResult[0].maxId || 0;

        const newId = maxId + 1;
  
        let insertApplicantSql = `INSERT INTO applicant (idApplicant, fullname, address, age, ScientificQualification, MobileNumber, email, priorExperiences, moreDetails, job_id, jobApplicantName)
                                  VALUES ('${newId}', '${fullname}', '${address}', '${age}', '${ScientificQualification}', '${MobileNumber}', '${email}', '${priorExperiences}', '${moreDetails}', '${jobId}', '${jname}')`;
  
        db.query(insertApplicantSql, (err, result) => {

          if (err) {
            throw err;
          }

          res.send('Successfully submitted application');

        });
      });
    });
  });
  

**// Delete job applications**

app.delete('/api/deleteApplications/:fullname/:job_id', (req, res) => {

    const fullname = req.params.fullname;

    const job_id = req.params.job_id;
  
    let deleteApplicantSql = `DELETE FROM applicant WHERE fullname = '${fullname}' AND job_id = ${job_id}`;
  
    db.query(deleteApplicantSql, (err, result) => {

      if (err) {
        throw err;
      }

      res.send('Successfully deleted applicant');
    });
  });

  
 ** //update job application**

  app.put('/api/updateApplications/:fullname/:job_id', (req, res) => {

    const fullname = req.params.fullname;

    const job_id = req.params.job_id;
  
    const { address, age, ScientificQualification, MobileNumber, email, priorExperiences, moreDetails } = req.body;
  
    let updateApplicantSql = `UPDATE applicant SET address = '${address}', age = '${age}', ScientificQualification = '${ScientificQualification}', MobileNumber = '${MobileNumber}', email = '${email}', priorExperiences = '${priorExperiences}', moreDetails = '${moreDetails}' WHERE fullname = '${fullname}' AND job_id = ${job_id}`;
  
    db.query(updateApplicantSql, (err, result) => {

      if (err) {
        throw err;
      }

      res.send('Successfully updated applicant');
    });
  });


  **// search All Applications**

  app.get('/api/searchAllApplications/:fullname', (req, res) => {

    const fullname = req.params.fullname;
  
    let searchApplicantsSql = `SELECT * FROM applicant WHERE fullname = '${fullname}'`;
  
    db.query(searchApplicantsSql, (err, result) => {

      if (err) {
        throw err;
      }

      res.send(result);
    });
  });


  **//Search for a job that has been applied for**

  app.get('/api/searchApplication/:fullname/:job_id', (req, res) => {

    const fullname = req.params.fullname;

    const job_id = req.params.job_id;
  
    let searchApplicantSql = `SELECT * FROM applicant WHERE fullname = '${fullname}' AND job_id = ${job_id}`;
  
    db.query(searchApplicantSql, (err, result) => {

      if (err) {
        throw err;
      }
      res.send(result);
    });
  });
  