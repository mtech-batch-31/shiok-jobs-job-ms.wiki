## Get Job Listing
Retrieve job listing

### Authentication
Requires JWT 

### URL
`POST /getJobs`
	
### Request JSON
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| email | string | login email of the user accessing the profile page. | Required |

### _Example Request_
```
{
  "email": "test@test.com"
}
```

### Response Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| name | string | Name of the user accessing the profile page. |
| jobTitle | string | Job title of the user if he is a job seeker |
| image | string | URL of the user's profile picture |
| about | string | Brief description of the user's profile |
| workingExperience | array | See below |
| company | string | Company name |
| yearStart | string | Start year at the company |
| yearEnd | string | Year of leaving the company |
| jobTitle | string | Highest job title at the company |
| experience | string | Brief description of the user's experience with the company |
| educationalExperience | array | See below |
| school | string | Name of the educational institution |
| year | string | Start year at the educational institution |
| description | string | Brief description of the user's experience at the educational institution |

### _Example Response_
```
{
  "index": 1,
  "pageSize": 5,
  "totalRecords":100,
  "Data": [
    {
      "company": "Sptel",
      "title": "Application Designer Lead",
      "jobScope": "Agile project team scrum lead".
      "salaryRangeStart": "10000",
      "salaryRangeEnd": "11000"
    },
    {
      "company": "Sptel",
      "title": "Application Designer Lead",
      "jobScope": "Agile project team scrum lead".
      "salaryRangeStart": "10000",
      "salaryRangeEnd": "11000"
    },
    {
      "company": "Sptel",
      "title": "Application Designer Lead",
      "jobScope": "Agile project team scrum lead".
      "salaryRangeStart": "10000",
      "salaryRangeEnd": "11000"
    }
  ]
}
```