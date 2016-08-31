For registration new user provide request POST to url [base_url]/register
with body form data
username: <sample_username>
email:   <sample_email>
password:   <sample_password>

![alt tag](https://github.com/Leo24/Libre/tree/auth_api/img/Selection_009.png?raw=true "Selection_009")
<img src="https://github.com/Leo24/Libre/tree/auth_api/img/Selection_009.png?raw=true" alt="alt tag" title="Selection_009" style="max-width:100%;">



For creating new token provide request POST to url [base_url]/oauth/access_token
with body form data
username: <email>
password: <user_password> that was set during registration
client_id: <>
client_secret: <>
grant_type: password

![](https://github.com/Leo24/Libre/tree/auth_api/img/Selection_009.png)

For getting test users data from database provide request GET to url [base_url]/api/users/{id}
                                                                     [base_url]/api/users/{id}
Set header
Authorization: Bearer <token>
Authorization: Bearer Huy9bZRJRs1jyzDmX4fGCdDy5X5riOygDIgHxxf9

Also token could be provided as param in url [base_url]/api/users/&access_token=Huy9bZRJRs1jyzDmX4fGCdDy5X5riOygDIgHxxf9

![alt tag](https://github.com/Leo24/Libre/tree/auth_api/img/Selection_010.png?raw=true "Selection_011")
<img src="https://github.com/Leo24/Libre/tree/auth_api/img/Selection_011.png?raw=true" alt="alt tag" title="Selection_011" style="max-width:100%;">
