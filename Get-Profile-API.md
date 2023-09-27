Welcome to the shiok-jobs-job-ms wiki!

## Get Job Seeker Profile
Retrieve job seeker profile

### Authentication
Requires JWT 

### URL
`POST /getProfile`
	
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
| jobTitle | string | Job title of the user if he is a job seeker, else N/A |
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
  "name": "Andrew Tan",
  "jobTitle": "Assistant Engineer",
  "image": "url",
  "about": "Job seeker with 10 years experience in programming",
  "workingExperience": [
    {
      "company": "sptel",
      "yearStart": "2012",
      "yearEnd": "2015",
      "jobTitle": "Engineer",
      "experience": "Performed engineering duties in multiple projects"
    },
    {
      "company": "sptel",
      "yearStart": "2012",
      "yearEnd": "2015",
      "jobTitle": "Engineer",
      "experience": "Performed engineering duties in multiple projects"
    },
    {
      "company": "sptel",
      "yearStart": "2012",
      "yearEnd": "2015",
      "jobTitle": "Engineer",
      "experience": "Performed engineering duties in multiple projects"
    }
  ],
  "educationalExperience": [
    {
      "school": "hwa chong institution",
      "year": "2000-2008",
      "description": "integrated programme"
    },
    {
      "school": "hwa chong institution",
      "year": "2000-2008",
      "description": "integrated programme"
    },
    {
      "school": "hwa chong institution",
      "year": "2000-2008",
      "description": "integrated programme"
    }
  ]
}
```