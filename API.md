# Overview
The API is a RESTful API.

# Get the statistic data
## View all
Request URI:
```
http://issuemyvisa.today/api/v1/view/all/<entries_per_page>/<page_number>
```
page_number starts from 0

Reply JSON data:
```
{"total_pages":6,
"data":[{"yearmonth":"2014-09","clear":2,"pending":42,"rejected":0,"total":44,"avg_wait":8},
        {"yearmonth":"2014-08","clear":68,"pending":93,"rejected":2,"total":165,"avg_wait":19},
        {"yearmonth":"2014-07","clear":366,"pending":162,"rejected":1,"total":532,"avg_wait":40},
        {"yearmonth":"2014-06","clear":319,"pending":83,"rejected":2,"total":404,"avg_wait":36},
        {"yearmonth":"2014-05","clear":191,"pending":35,"rejected":1,"total":230,"avg_wait":26}
]}
```
## View by month
Request URI:
```
http://issuemyvisa.today/api/v1/view/month/<year>/<month>/<entries_per_page>/<page_number>
```
Reply JSON data:
```
```
## View by recent cases
Request URI:
```
http://issuemyvisa.today/api/v1/view/recent/<within>/<type>/<entries_per_page>/<page_number>
```
within stands for within how many days from now. type is an integer value that 1 means "pending", 2 means "issued", 3 means "rejected"

Reply JSON data:
```
```
## Search by Email
Request URI:
```
http://issuemyvisa.today/api/v1/view/email/<email>/<entries_per_page>/<page_number>
```
Reply JSON data:
```
```
# Case detail
## Get the detail of one case
Request URI:
```
http://issuemyvisa.today/api/v1/cases/detail/<caseid>/<entries_per_page>/<page_number>
```
Here the caseid is the id of this record in detabase.

Reply JSON data:
```
```
## Update the detail of one case
Request URI:
```
http://issuemyvisa.today/api/v1/cases//<entries_per_page>/<page_number>
```
Reply JSON data:
```
```
## Create a new case
Request Method: POST  Request URI:
```
http://issuemyvisa.today/api/v1/cases/add
```
Form content names:

| Form Label    | Field Name |    Requirement    |   Comment  |
| ------------- |:------|:-------|:-----|
| DOS Case ID   | dos_id     |  Not NULL | The Case ID on ds-160 / the case id that is used on ceac |
| Email         | email      |  valid email address |  Email |
| First Name | firstname     |    | |
| Last Name | lastname      |   | |
| Visa Type | visatype     |  required |  refer to /common/types.php |
| Visa Entry |visaentry     | required  |  refer to /common/types.php |
| US Consulate | consulate     | required  | refer to /common/types.php |
| Years In USA | yearsinusa    |   |  |
| Citizenship | citizenship    |   |  |
| University(College) | university     |   | |
| Degree | degree     |   | refer to /common/types.php |
| Major | major     |   |  |
| Employer | employer     |   |  |
| Job Title | jobtitle    |    |  |
| Apply Date | applydate     | Required, format like 2014-10-02  |  |
| Note       | note     | | |

Reply JSON data:
```
Failure: id is -1 indicates insert failed. error can have multiple reasons.
 {   "id":"-1",
     "error":
          {
              "dos_id":"Please fill in Case ID!",
              "email":"Please use a valid email address!"
          }
}

Succeed: id is the id of the new case added
{
id: "16685"
}
```
