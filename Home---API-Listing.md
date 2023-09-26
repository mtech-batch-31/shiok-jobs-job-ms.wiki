Welcome to the shiok-jobs-job-ms wiki!

Here is the API design for Job Seeker Get Jobs:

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

## Get Job Seeker Profile
Retrieve job seeker profile

### Authentication
Requires JWT 

### URL
`POST /getProfile`
	
### Request JSON
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| user_id | integer | ID of the user creating the board. | Required |
| name | string | Desired name of the board being created. | Required |

### _Example Request_
    let formData = new FormData();
	formData.append(board["user_id"], 1);
	formData.append(board["name"], "My Board");

    fetch(`http://localhost:3000/boards`, {
        credentials: 'include',
        method: 'post',
        body: formData
    }).then(response => response.json())
      .then(json => ...);

### Response Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the created board. |
| user_id | integer | User ID of the created board. |
| name | string | Name of the created board. |

### _Example Response_
	{
  "name": "Andrew Tan",
  "jobTitle": "Assistant Engineer",
  "image": "url",
  "about": "Job seeker with 10 years experience in programming",
  "WorkingExperience": [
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
  "EducationalExperience": [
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
